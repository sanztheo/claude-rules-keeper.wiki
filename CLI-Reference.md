# CLI Reference

The `crk` command-line tool gives you full control over your backups, rules, and task tracking.

## Installation

Installed automatically to `~/.local/bin/crk` by the installer. Make sure `~/.local/bin` is in your PATH.

## Commands

### `crk status`

Dashboard showing overall state:

```
claude-rules-keeper v1.2.0
===========================
Last compaction:  2026-02-05 14:30 (auto) - 2h ago
Total compactions: 7
Backups stored:   7/10
Current task:     "Implement OAuth2 login flow"
Hooks:            pre-compact [OK]  session-start [OK]
```

### `crk rules`

Show all active rules across all scopes (session + global + project):

```
$ crk rules

Session Rules (2)
  - Use async/await for this task
  - Keep functions under 20 lines

Global Rules (1)
  - Never include Co-Authored-By in commits

Project Rules: my-app (1)
  - Use Zod for input validation
```

### `crk presets`

List saved rule presets:

```
$ crk presets

Saved Presets

  typescript-strict  (5 rules, 2026-02-01)
  react-hooks        (3 rules, 2026-01-28)
```

### `crk task`

Show the current task context.

### `crk task set`

Set the current task. Opens `$EDITOR` if set, otherwise reads from stdin:

```bash
echo "Implement user auth" | crk task set
```

### `crk task clear`

Reset the task to the empty template.

### `crk backups`

List all context backups with timestamps.

### `crk backups show`

Display the content of the most recent backup.

### `crk restore`

Restore the latest backup as the current task.

### `crk config`

Show all configuration values.

### `crk config set <key> <value>`

Update a configuration value:

```bash
crk config set max_backups 20
crk config set language fr
```

### `crk help`

Show the help message with all commands.

### `crk version`

Print the current version.
