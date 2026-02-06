# claude-rules-keeper

**Claude Code never forgets your rules.** Persistent rules & context that survive compaction.

## Quick Install

```bash
curl -fsSL https://raw.githubusercontent.com/sanztheo/claude-rules-keeper/main/install.sh | bash
```

## Pages

- [[How It Works]] - 2-layer protection, hooks, and the 4-scope rules system
- [[Slash Commands]] - All 9 commands to manage your rules
- [[CLI Reference]] - The `crk` command-line tool
- [[Configuration]] - Settings and customization
- [[FAQ]] - Common questions
- [[Changelog]] - Release history and bug fixes

## Overview

| Feature | Description |
|---|---|
| **2-layer protection** | CLAUDE.md rules (passive) + active skill = ~97%+ compliance |
| **4-scope rules** | Session, Global, Project, Task |
| **9 slash commands** | `/rules`, `/rules-global`, `/rules-project`, `/rules-create`, `/rules-show`, `/rules-remove`, `/rules-clear`, `/rules-save`, `/rules-load` |
| **Auto-detection** | Claude detects preferences in conversation and saves them |
| **Pre-compact backup** | Context is backed up before every compaction |
| **Guaranteed recovery** | Rules injected via `additionalContext` after compaction |
| **Zero dependencies** | Pure bash, works on macOS and Linux |
