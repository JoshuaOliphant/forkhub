# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What is ForkHub?

ForkHub monitors the constellation of forks around GitHub repositories, uses a Claude Agent SDK agent to classify what changed and why, and surfaces interesting divergences through configurable digest notifications. It's a **Python library first** — the CLI consumes the library. Future consumers (web UI, GitHub Action) would also consume the library. Nothing interesting should live only in the CLI layer.

## Commands

```bash
# Package management
uv sync                          # Install dependencies
uv add <package>                 # Add dependency
uv run forkhub <command>         # Run CLI
uv run forkhub web               # Serve the Explore web UI (FastAPI → http://127.0.0.1:8000)

# Testing
uv run pytest                    # Run all tests
uv run pytest tests/test_foo.py  # Single file
uv run pytest -k "test_name"    # Single test by name
uv run pytest -x                # Stop on first failure
uv run pytest -m "not integration"  # Skip integration tests
uv run pytest -m "not slow"     # Skip slow tests (model downloads)

# Linting & formatting
uv run ruff check src/ tests/   # Lint
uv run ruff format src/ tests/  # Format

# Type checking
uv run ty check                 # Type check (Astral's ty)
```

## Architecture

### Module map

```
src/forkhub/
├── __init__.py          # ForkHub class (public API entry point)
├── models.py            # Pydantic models + StrEnums
├── interfaces.py        # @runtime_checkable Protocols (extension points)
├── database.py          # Async SQLite + sqlite-vec
├── config.py            # Pydantic Settings (TOML + env vars)
├── providers/
│   └── github.py        # GitHubProvider (githubkit async)
├── embeddings/
│   └── local.py         # LocalEmbeddingProvider (sentence-transformers)
├── notifications/
│   └── console.py       # ConsoleBackend (Rich-formatted terminal output)
├── services/
│   ├── tracker.py       # Repo discovery, track/untrack/exclude/include
│   ├── sync.py          # Fork sync pipeline + analyzer invocation
│   ├── cluster.py       # Cosine-similarity clustering
│   └── digest.py        # Signal filtering, digest generation/delivery
├── agent/
│   ├── tools.py         # Custom MCP tools via create_tools() factory
│   ├── prompts.py       # System prompts for coordinator + subagents
│   ├── agents.py        # diff_analyst, digest_writer AgentDefinitions
│   ├── hooks.py         # Cost tracker + rate limit guard hooks
│   └── runner.py        # ClaudeAnalyzer (Analyzer protocol, batching)
├── cli/
│   ├── app.py           # Root Typer app (commands + sub-apps)
│   ├── helpers.py       # async_command decorator, get_services()
│   ├── formatting.py    # Rich tables, panels, significance bars
│   └── *_cmd.py         # One module per command group
└── web/                 # FastAPI Explore UI (consumes the library)
    ├── app.py           # create_app(): routes + Jinja2Templates + StaticFiles
    ├── data.py          # build_explore_data() — library models → frontend JSON
    ├── templates/       # explore.html (server data injected via {{ data|tojson }})
    └── static/          # Observatory CSS + constellation/inspector JS (vanilla)
```

### Library-first with Protocol-based plugins

The core library exposes a `ForkHub` class (`__init__.py`) as the public API — an async context manager with injectable providers. Extension points use Python `Protocol` classes (structural typing) defined in `interfaces.py`:

- **`GitProvider`** — fetches repo/fork data (implemented: `GitHubProvider` via githubkit async)
- **`NotificationBackend`** — delivers digest notifications (implemented: `ConsoleBackend`)
- **`EmbeddingProvider`** — generates text embeddings for cluster detection (implemented: `LocalEmbeddingProvider` via sentence-transformers)

### Agent SDK coordinator + subagent pattern

Analysis uses the Claude Agent SDK (`claude-agent-sdk` package) with custom in-process tools (not a separate MCP server):

1. **Coordinator agent** — gets tools to explore forks (list_forks, get_fork_summary, get_file_diff, etc.)
2. **diff-analyst subagent** (Sonnet) — deep-dives individual forks, calls `store_signal` for findings
3. **digest-writer subagent** (Haiku) — composes notification digests from accumulated signals

The agent decides what to investigate. It starts with file lists + commit messages (cheap), then fetches full diffs only for interesting files. Budget caps (`max_budget_usd`) prevent runaway costs.

### Data flow: sync → analyze → digest

```
forkhub sync  →  discover forks (GitHub API)  →  compare (HEAD SHA changed?)
              →  agent session (classify changes, store signals)  →  update clusters

forkhub digest  →  query signals since last digest  →  digest-writer agent  →  deliver via backends
```

### Web UI (Explore zone)

`forkhub web` launches a FastAPI app (`web/app.py`) that serves the **Explore**
zone — an interactive SVG "fork constellation" (the Observatory identity, see
`PRODUCT.md`/`DESIGN.md`). It is a **library consumer**, not a separate data
path: `web/data.py:build_explore_data()` maps `Fork` + `Signal` + cluster
members (via `ForkHub.get_signals`/`get_cluster_members`) into the JSON the
frontend reads, server-injected into `templates/explore.html` as
`{{ data|tojson }}` (Jinja autoescaped). `GET /{owner}/{repo}` renders a tracked
repo; `GET /` redirects to the first tracked repo (empty state if none). The
vanilla-JS frontend (`static/js/`) escapes all untrusted fields and is null-safe
for unanalyzed forks (`signal: None`). The render path emits a `web.explore`
otel span. Don't put data logic in the web layer — add it to the library.

### Database

SQLite + sqlite-vec (vector similarity for clustering). Single file at `~/.local/share/forkhub/forkhub.db`. Key tables: `tracked_repos`, `forks`, `signals`, `clusters`, `cluster_members`, `digest_configs`, `digests`. Schema is in `spec.md` §8.

### Signals and clusters

A **signal** is a classified change (categories: feature, fix, refactor, config, dependency, removal, adaptation, release) with a significance score 1-10. When multiple forks make similar changes independently, they form **clusters** — detected via vector similarity of signal embeddings.

### Configuration

`forkhub.toml` in `~/.config/forkhub/` or project root. Pydantic Settings with env var overrides (`GITHUB_TOKEN`, `ANTHROPIC_API_KEY`).

## Key Patterns

### Closure-based dependency injection for agent tools

Agent SDK `@tool` handlers only accept `args: dict`. Use a factory function that returns tool instances closing over injected dependencies:

```python
def create_tools(db, provider, embedding) -> list[SdkMcpTool]:
    @tool("list_forks", "...", schema)
    async def list_forks(args):
        # db, provider available via closure
        ...
    return [list_forks, ...]
```

### Service layer bridges Pydantic ↔ DB dicts

Services accept/return Pydantic models but convert to `dict[str, Any]` for the database layer using `model.model_dump()` with datetime/JSON serialization.

### Async CLI via decorator

Typer doesn't natively support async. The `async_command` decorator in `cli/helpers.py` wraps async `_impl()` functions with `asyncio.run()`. Each command module has a testable `_impl()` and a thin Typer wrapper.

### Graceful sqlite-vec degradation

sqlite-vec may fail to load on some platforms. Always check `db.vec_enabled` before vector operations. Clustering falls back to non-vector mode when unavailable.

### Env var precedence over TOML

Pydantic Settings `**kwargs` override env vars. The `_merge_env_over_toml()` function in `config.py` explicitly checks `os.environ` and overlays values on TOML data before constructing settings, ensuring: env vars > TOML > defaults.

## Dos

- Use Pydantic models (not ORM) for all data structures — see `models.py`
- Use async throughout — githubkit and the Agent SDK are both async
- Use `uuid4` strings for all primary keys
- Store JSON arrays as TEXT columns in SQLite (e.g., `files_involved`, `signal_ids`)
- Keep CLI layer thin — it should only parse args, call library services, and format output with Rich
- Use ETag caching for GitHub API conditional requests to minimize rate limit usage
- Track HEAD SHA per fork to skip unchanged forks during sync
- All files start with 2-line `ABOUTME:` comments

## Don'ts

- Don't put business logic in CLI commands — keep them as thin `_impl()` + wrapper pairs
- Don't pass `**toml_data` directly to Pydantic Settings constructors — use `_merge_env_over_toml()`
- Don't assume sqlite-vec is available — always gate on `db.vec_enabled`
- Don't use `claude-ai` or `anthropic` for agent features — the package is `claude-agent-sdk`

## Testing

Test conventions:

- **pytest-asyncio** with `asyncio_mode = "auto"` — async tests just work
- **respx** for mocking HTTP in GitHub provider tests
- **Shared stubs** in `tests/stubs.py` — `StubGitProvider`, `StubNotificationBackend`, `StubEmbeddingProvider`, and factory helpers (`make_tracked_repo`, `make_fork`, etc.)
- **Shared fixtures** in `tests/conftest.py` — `db`, `provider`, `backend`, `embedding_provider`, `repo_in_db`, `fork_in_db`
- **Real stubs** only (protocol-conforming classes), no `unittest.mock`; import them from `tests/stubs.py` and `tests/conftest.py` rather than defining local copies
- **Integration tests** marked `@pytest.mark.integration` — require real DB, may need API keys
- **Slow tests** marked `@pytest.mark.slow` — e.g., model downloads
- **Before adding tests**: search the test files for overlapping coverage, and parameterize or extend an existing test instead of adding a near-duplicate

### Coverage policy: 100% required

The unit-test suite must hit **100% statement coverage** of `src/forkhub`.
This is enforced by `coverage.fail_under = 100` in `pyproject.toml`, so the
test command itself fails when coverage drops below 100%.

How to run the gate locally:

```bash
uv run pytest --cov=src/forkhub --cov-report=term-missing -m "not integration and not slow"
```

The full rule, including testability patterns and exclusion guidance, is in
[.claude/rules/coverage.md](.claude/rules/coverage.md). It loads automatically
into every Claude Code session.

## Non-Interactive Shell Commands

Use non-interactive flags with file operations, because a confirmation prompt hangs the session.

Shell commands like `cp`, `mv`, and `rm` may be aliased to include `-i` (interactive) mode on some systems, causing the agent to hang indefinitely waiting for y/n input.

```bash
# Force overwrite without prompting
cp -f source dest           # NOT: cp source dest
mv -f source dest           # NOT: mv source dest
rm -f file                  # NOT: rm file

# For recursive operations
rm -rf directory            # NOT: rm -r directory
cp -rf source dest          # NOT: cp -r source dest
```

Other commands that may prompt:
- `scp` - use `-o BatchMode=yes` for non-interactive
- `ssh` - use `-o BatchMode=yes` to fail instead of prompting
- `apt-get` - use `-y` flag
- `brew` - use `HOMEBREW_NO_AUTO_UPDATE=1` env var

## Issue Tracking

Issues live in Linear: team `OLI`, project `Claude plugins`, label `repo:forkhub`. Pull requests stay on GitHub. Commands and records are in `docs/agents/issue-tracker.md`.

Historical note: issues before 2026-12-22 were GitHub Issues, and before that beads.
See `docs/beads-migration.md` for the map from bead IDs to GitHub issue numbers.

## Session Completion

Work isn't finished until it is pushed, because unpushed commits are stranded on one machine. When ending a work session:

1. File issues for anything that needs follow-up.
2. If code changed, run the quality gates (tests, linters, builds).
3. Push: `git pull --rebase`, then `git push`; `git status` should show the branch up to date with origin. Push it yourself rather than handing the push back to the user, and if the push fails, resolve the cause and retry.
4. Clean up what this session created: its own stashes and merged branches. Leave other stashes and branches alone.
5. Hand off: a short note of what changed and what is left.

## Agent skills

- Tests and verification: `docs/agents/testing.md`; run `uv run python scripts/verify.py`.
- Acceptance mappings: `docs/agents/acceptance.md` retains open and closed issue rows.
- Issue tracking and rulings: `docs/agents/issue-tracker.md`.
- Observability: `docs/agents/observability.md` records the existing stack and health limits.

## Spec

The full technical specification is in [spec.md](spec.md). Reference it for data model schemas, agent tool signatures, CLI command tree, config format, and cost estimates.
