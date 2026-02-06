# Configuration

## Config File

Located at `~/.claude/rules-keeper/config.json`. Managed via `crk config`.

## Settings

| Key | Default | Description |
|---|---|---|
| `max_backups` | `10` | Maximum backup files to keep (oldest rotated out) |
| `language` | `"en"` | Language preference |
| `auto_confirm_after_compact` | `false` | Auto-confirm task after compaction |
| `backup_transcript` | `true` | Include transcript info in backups |

## Examples

```bash
# View all settings
crk config

# Keep more backups
crk config set max_backups 20

# Change language
crk config set language fr
```

## File Structure

```
~/.claude/
├── rules-keeper/
│   ├── rules.md              # Global persistent rules
│   ├── session-rules.md      # Session rules (auto-cleared on new conv)
│   ├── projects/
│   │   └── my-app/
│   │       └── rules.md      # Project-specific rules
│   ├── presets/
│   │   └── typescript.md     # Saved rule presets
│   ├── backups/              # Rotating context snapshots
│   ├── current-task.md       # Current task state
│   ├── state.json            # Compaction stats
│   └── config.json           # User preferences
├── commands/
│   ├── rules.md              # /rules (session)
│   ├── rules-global.md       # /rules-global (permanent)
│   ├── rules-create.md       # /rules-create (reformulate)
│   ├── rules-project.md      # /rules-project (per-project)
│   ├── rules-show.md         # /rules-show (display all)
│   ├── rules-remove.md       # /rules-remove (delete by number)
│   ├── rules-clear.md        # /rules-clear (clear session)
│   ├── rules-save.md         # /rules-save (preset)
│   └── rules-load.md         # /rules-load (preset)
├── hooks/
│   ├── pre-compact.sh        # Backup before compaction
│   └── session-start.sh      # Rules + context injection
├── skills/
│   └── rules-keeper/
│       └── SKILL.md          # Active skill (Layer 2)
├── settings.json             # Claude Code hooks config
└── CLAUDE.md                 # Guard markers (Layer 1)
```
