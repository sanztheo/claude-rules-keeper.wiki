# How It Works

## 2-Layer Protection

```
  LAYER 1: CLAUDE.md Rules (passive)          ~70% compliance alone
  ──────────────────────────────────
  Injected into ~/.claude/CLAUDE.md
  between guard markers. Claude reads
  these as system instructions.

          +

  LAYER 2: rules-keeper Skill (active)       ~90% compliance alone
  ──────────────────────────────────────
  Installed to ~/.claude/skills/
  Invoked at the START of every
  conversation. Claude actively follows
  the skill + auto-detects new rules.

          =

  COMBINED: ~97%+ compliance
```

## 4-Scope Rules System

| Scope | File | Lifetime |
|---|---|---|
| **Session** | `~/.claude/rules-keeper/session-rules.md` | Current conversation only (cleared on new conv, survives compaction) |
| **Global** | `~/.claude/rules-keeper/rules.md` | Permanent, all conversations |
| **Project** | `~/.claude/rules-keeper/projects/<name>/rules.md` | Permanent, when in that project |
| **Task** | `~/.claude/rules-keeper/current-task.md` | Current work context |

### Session Rules

Default scope. When you say "use async/await", it's saved as a **session rule** - active for this conversation only. Survives compaction but auto-cleared when you start a new conversation.

### Global Rules

For permanent preferences. When you say "toujours utiliser async/await" (keyword "toujours"/"always"), it's saved as a **global rule** that applies everywhere.

### Project Rules

Per-repo rules. Detected automatically via `git rev-parse --show-toplevel`. Only active when you're in that project directory.

## The Flow

```
  You're coding with Claude Code
              |
              v
  +-----------------------------+
  |   rules-keeper skill        |  <- Layer 2 (active)
  |   loads at conversation     |
  |   start                     |
  |                             |
  |  * Reads session rules      |
  |  * Reads global rules       |
  |  * Reads project rules      |
  |  * Auto-detects new rules   |
  |  * Writes task state        |
  +-------------+---------------+
                |
  Context window fills up (~75-92%)
                |
                v
  +-----------------------------+
  |     PreCompact Hook         |  <- Backup layer
  |                             |
  |  * Extracts context from    |
  |    transcript               |
  |  * Creates timestamped      |
  |    backup                   |
  +-------------+---------------+
                |
       Compaction happens
                |
                v
  +-----------------------------+
  |    SessionStart Hook        |  <- Recovery layer
  |                             |
  |  * Injects global rules     |
  |  * Injects project rules    |
  |  * Injects session rules    |
  |  * Injects task context     |
  |    via additionalContext     |
  +-----------------------------+
```

## Design Principles

| Principle | How |
|---|---|
| **2-layer protection** | Passive rules + active skill = ~97%+ compliance |
| **Zero dependencies** | Pure bash, no Node/Python runtime needed |
| **Never overwrites** | Merges into `settings.json`, appends to `CLAUDE.md` with guard markers |
| **Idempotent** | Running install twice produces the same result |
| **Atomic writes** | Uses `tmp + mv` pattern to prevent file corruption |
| **JSON fallback chain** | `jq` > `python3` > `grep/sed` (works everywhere) |
| **Guaranteed recovery** | SessionStart hook injects via `additionalContext` - no reliance on Claude reading files |
