# Slash Commands

All commands are available directly in Claude Code conversations.

## Commands Reference

| Command | Description | Scope |
|---|---|---|
| `/rules <text>` | Add a rule for this conversation | Session |
| `/rules-global <text>` | Add a permanent rule | Global |
| `/rules-project <text>` | Add a rule for the current project | Project |
| `/rules-create <text>` | Claude reformulates, you validate | Session |
| `/rules-show` | Display all active rules | Read-only |
| `/rules-remove` | Remove a specific rule by number | Any |
| `/rules-clear` | Clear all session rules | Session |
| `/rules-save <name>` | Save current rules as a preset | Presets |
| `/rules-load <name>` | Load a preset into session | Presets |

## Usage Examples

### Add a session rule

```
/rules use async/await instead of .then()
```

This adds the rule to `session-rules.md`. It will survive compaction but be cleared when you start a new conversation.

### Add a permanent rule

```
/rules-global Never include Co-Authored-By in commits
```

This rule persists forever across all conversations.

### Add a project rule

```
/rules-project Use Zod for all input validation
```

Only active when working in the current git repository.

### Create a rule with reformulation

```
/rules-create no any types
```

Claude will reformulate it into a clear, actionable rule and ask for your validation before saving.

### View all active rules

```
/rules-show
```

Displays rules from all scopes (session, global, project) in a single view.

### Remove a specific rule

```
/rules-remove
```

Shows all rules with numbers across all scopes. Pick which one to delete.

```
/rules-remove session 2
```

Directly removes rule #2 from session scope.

### Clear session rules

```
/rules-clear
```

Removes all session rules at once. Global and project rules are untouched.

### Save/Load presets

```
/rules-save typescript-strict
/rules-load typescript-strict
```

Save your current rules as a named preset, then reload them in any future conversation.

## Auto-Detection

The rules-keeper skill automatically detects preferences stated in conversation:

| What you say | Where it's saved |
|---|---|
| "use async/await" | Session rules |
| "toujours utiliser async/await" | Global rules (keyword "toujours"/"always") |
| "dans ce projet on utilise Zod" | Project rules |
