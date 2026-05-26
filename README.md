# andoruray Claude Guidelines

A Claude Code plugin that applies consistent coding discipline across all projects.

## What it does

Loads four behavioral principles into every Claude Code session:

1. **Think before coding** — surface assumptions, tradeoffs, and confusion before writing
2. **Keep it simple** — minimum implementation, no premature abstraction
3. **Make surgical changes** — diffs stay tied to the request
4. **Define and verify the goal** — checkable outcomes, loop until verified

## How it works

Two complementary mechanisms:

| Layer | File | When it activates |
|---|---|---|
| Always-on guidelines | `CLAUDE.md` (copy to `~/.claude/`) | Every project, every session |
| Invocable skill | `skills/andoruray-guidelines/SKILL.md` | On demand via `/andoruray-guidelines` |

## Install

### Always-on guidelines (recommended)

Copy `CLAUDE.md` to `~/.claude/CLAUDE.md`:

```bash
cp CLAUDE.md ~/.claude/CLAUDE.md
```

This loads the principles silently in every project.

### Invocable skill (plugin)

Install this repo as a Claude Code plugin to make `/andoruray-guidelines` available anywhere:

```bash
claude plugins install h20ray/andoruray-claude-guidelines
```

## Structure

```
.claude-plugin/          Plugin manifest (Claude Code)
skills/andoruray-guidelines/
  SKILL.md               Invocable skill definition
CLAUDE.md                Standalone global guidelines
README.md                This file
```

## License

MIT
