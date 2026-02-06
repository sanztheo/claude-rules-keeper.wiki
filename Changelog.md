# Changelog

All notable changes to claude-rules-keeper.

---

## 2026-02-06 — fix: project detection in monorepo setups

**Commit:** [`7b56cc1`](https://github.com/sanztheo/claude-rules-keeper/commit/7b56cc1)

### Problem

`git rev-parse --show-toplevel` climbs the directory tree until it finds a `.git`. In monorepo or nested directory setups (e.g. `~/Desktop/Pennote/` with no `.git`, but `~/Desktop/Pennote/pen-backend/.git`), it could resolve to `$HOME` — making the project name the OS username instead of the actual project.

**Impact:** `/rules-add-project` saved rules to the wrong project directory. `/rules-show` and `/rules-status` could not find existing project rules.

### Fix

Added a `$HOME` guard: if `git rev-parse --show-toplevel` returns `$HOME` (or fails), fall back to `basename $(pwd)`.

**Files changed (7):**
- `bin/crk` — `cmd_rules()` project detection
- `hooks/session-start.sh` — `detect_project_name()` function
- `commands/rules-add-project.md` — updated instructions
- `commands/rules-remove.md` — updated instructions
- `commands/rules-save.md` — updated instructions
- `skills/rules-keeper/SKILL.md` — updated step 3
- `templates/claude-rules.md` — updated CLAUDE.md template

---

## 2026-02-05 — fix: clean up old command names on install upgrade

**Commit:** [`9b63fcb`](https://github.com/sanztheo/claude-rules-keeper/commit/9b63fcb)

Ensures that stale slash command files from previous versions are removed during upgrade.

---

## 2026-02-05 — docs: fix stale /rules references in FAQ

**Commit:** [`0c65e7d`](https://github.com/sanztheo/claude-rules-keeper/commit/0c65e7d)

Updated FAQ to use the new `/rules-*` command names.

---

## 2026-02-05 — refactor: rename slash commands for clarity

**Commit:** [`efa5ad7`](https://github.com/sanztheo/claude-rules-keeper/commit/efa5ad7)

Renamed all slash commands to `rules-add`, `rules-add-smart`, `rules-add-global`, `rules-add-project`, etc. for consistency.

---

## 2026-02-04 — feat: add /rules-doctor, /rules-upgrade, /rules-status

**Commit:** [`b717647`](https://github.com/sanztheo/claude-rules-keeper/commit/b717647)

New diagnostic and maintenance commands for self-service troubleshooting.
