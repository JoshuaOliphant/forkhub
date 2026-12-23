# Agent Instructions

Issues live in Linear: team `OLI`, project `Claude plugins`, label `repo:forkhub`. See `docs/agents/issue-tracker.md`.

For the full project guide (architecture, testing, patterns), see `CLAUDE.md`.

Historical note: issues before 2026-12-22 were GitHub Issues, and before that beads.
See `docs/beads-migration.md` for the map from bead IDs to GitHub issue numbers.

## Agent skills

- Tests and verification: `docs/agents/testing.md`; run `uv run python scripts/verify.py`.
- Acceptance mappings: `docs/agents/acceptance.md` retains open and closed issue rows.
- Issue tracking and rulings: `docs/agents/issue-tracker.md`.
- Observability: `docs/agents/observability.md` records the existing stack and health limits.

## Issues

Issue commands, the labels that exist, and where rulings go are in
`docs/agents/issue-tracker.md`. Reference the owning issue in commits and PR bodies
("Fixes #42").

## Session Completion

Work isn't finished until it is pushed, because unpushed commits are stranded on one machine. When ending a work session:

1. File issues for anything that needs follow-up (see `docs/agents/issue-tracker.md`).
2. If code changed, run the quality gates:
   ```bash
   uv run pytest --cov=src/forkhub -m "not integration and not slow"
   uv run ruff check src/ tests/
   uv run ruff format --check src/ tests/
   ```
3. Push: `git pull --rebase`, then `git push`; `git status` should show the branch up to date with origin. If the push fails, resolve the cause and retry.
4. Hand off: a short note of what changed and what is left.

## Non-Interactive Shell Commands

Use non-interactive flags with file operations, because a confirmation prompt hangs the session.

Shell commands like `cp`, `mv`, and `rm` may be aliased to include `-i` (interactive) mode on some systems, causing the agent to hang indefinitely waiting for y/n input.

**Use these forms instead:**
```bash
# Force overwrite without prompting
cp -f source dest           # NOT: cp source dest
mv -f source dest           # NOT: mv source dest
rm -f file                  # NOT: rm file

# For recursive operations
rm -rf directory            # NOT: rm -r directory
cp -rf source dest          # NOT: cp -r source dest
```

**Other commands that may prompt:**
- `scp` - use `-o BatchMode=yes` for non-interactive
- `ssh` - use `-o BatchMode=yes` to fail instead of prompting
- `apt-get` - use `-y` flag
- `brew` - use `HOMEBREW_NO_AUTO_UPDATE=1` env var
