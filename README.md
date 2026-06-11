# Skill Manager

[English](README.md) | [简体中文](README.zh-CN.md)

A Claude Code or Codex skill for managing skills across directories. Inventory, link, unlink, migrate, remove, and repair — all from one interactive command.

## What It Does

Many AI coding tools (Claude Code, Codex, cc-switch) each store skills in their own directories, leading to duplicates and version drift. Skill Manager consolidates everything into one source directory (`~/.agents/skills/`) with symlinks pointing to the appropriate discovery paths.

**Core workflow:** invoke `/skill-manager` → automatic inventory → choose an action.

### Actions

| Action | Description |
|--------|-------------|
| **inventory** | Always runs first. Lists all skills, detects broken links, duplicates, and missing links. |
| **link** | Add a symlink in `~/.claude/commands/` or `~/.claude/skills/` for an existing skill. |
| **unlink** | Remove a symlink without deleting the source skill. |
| **remove** | Delete a skill entirely (source + all symlinks). Requires confirmation. |
| **migrate** | Move a skill from another directory into `~/.agents/skills/` and create symlinks. |
| **repair** | Fix broken symlinks and add missing links. |

## Directory Model

```
~/.agents/skills/          ← source files (single copy)
  ├── commit/
  ├── drawio-skill/
  ├── docx/
  └── ...

~/.claude/commands/        ← symlinks (slash + auto-trigger)
  ├── commit → ~/.agents/skills/commit
  └── ...

~/.claude/skills/          ← symlinks (auto-trigger only)
  ├── docx → ~/.agents/skills/docx
  └── ...
```

Key insight: `commands/` provides both slash invocation and auto-triggering. `skills/` only provides auto-triggering. Placing a skill in `commands/` gives you both entry points.

## Repository Layout

```text
skill-manager/
├── README.md
├── README.zh-CN.md
├── LICENSE
├── .gitignore
└── skills/
    └── skill-manager/
        └── SKILL.md
```

## Installation

Copy the skill directory to your agents skills path and create a symlink in Claude Code's commands directory:

```bash
mkdir -p ~/.agents/skills
cp -a skills/skill-manager ~/.agents/skills/

# Slash invocation (commands/ = slash + auto-trigger)
ln -s ~/.agents/skills/skill-manager ~/.claude/commands/skill-manager
```

After installation, invoke `/skill-manager` in Claude Code, or say "查看技能" / "管理技能" to auto-trigger.

## Requirements

- Claude Code with `AskUserQuestion` support for interactive file selection.
- No external dependencies — uses only shell commands (`ls`, `ln`, `rm`, `find`, `readlink`, `diff`).

## License

MIT