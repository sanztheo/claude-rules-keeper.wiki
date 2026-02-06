# FAQ

## Does this work with manual /compact too?

Yes. The `PreCompact` hook fires for both automatic and manual compaction events. Both are backed up with the type recorded (`auto` or `manual`).

## Will this slow down Claude Code?

No. The hooks run in under 100ms. The skill adds zero latency - it's just instructions that Claude reads at task start.

## What if I don't have jq installed?

The tool falls back to `python3` for JSON operations, then to `grep/sed` as a last resort. Most systems have at least one of these available.

## Why two layers instead of one?

Testing showed that a CLAUDE.md rule alone achieves ~70% compliance - Claude sometimes skips following it. The skill layer actively triggers at conversation start, bringing compliance to ~90%+. Combined, they provide near-100% coverage.

## What's the difference between session, global, and project rules?

- **Session rules** (`session-rules.md`) live for the current conversation only. They survive compaction but are cleared when you open a new conversation.
- **Global rules** (`rules.md`) apply in every conversation, forever.
- **Project rules** (`projects/<name>/rules.md`) apply only when you're in a specific git repo.

`/rules` defaults to session scope. Use `/rules-global` for permanent rules.

## What are presets?

Presets let you save a snapshot of your current rules and reload them later. Use `/rules-save typescript-strict` to save, `/rules-load typescript-strict` to reload. Think of them as rule "profiles".

## How does recovery work after compaction?

The `SessionStart` hook detects compaction via the `"compact"` matcher. It injects global rules, project rules, session rules, and task context directly into Claude's context using `additionalContext` - guaranteed injection, not optional file reading.

On new conversations (no compaction), a second SessionStart hook (without matcher) clears session rules automatically.

## How do I uninstall?

```bash
curl -fsSL https://raw.githubusercontent.com/sanztheo/claude-rules-keeper/main/uninstall.sh | bash
```

The uninstaller removes everything cleanly: hook entries from `settings.json`, guard markers from `CLAUDE.md`, the skill, slash commands, and optionally preserves your backups.

## Is this the same as adxmcollins/rulekeeper?

No. [rulekeeper](https://github.com/adxmcollins/rulekeeper) syncs rule files across projects. **claude-rules-keeper** protects your rules and context from being lost during compaction. Different problems, complementary tools.
