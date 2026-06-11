---
name: skill-manager
description: Manage skills across directories. Use when the user invokes /skill-manager or asks to manage, list, add, remove, migrate, or audit skills. Also use for Chinese requests such as 管理技能, 查看技能, 安装技能链接, 删除技能, 迁移技能, 检查技能.
allowed-tools: Bash(ls:*), Bash(ln:*), Bash(rm:*), Bash(mv:*), Bash(find:*), Bash(readlink:*), Bash(diff:*), Bash(mkdir:*), Bash(test:*), Bash(file:*), Bash(realpath:*), AskUserQuestion, Read, Glob
argument-hint: "[skill-name]"
---

# Skill Manager

Manage the skill directory structure on this machine. All source files live in `~/.agents/skills/`, with symlinks in `~/.claude/commands/` (slash + auto-trigger) or `~/.claude/skills/` (auto-trigger only).

## Workflow

**Always start with inventory, then ask the user what to do next.**

1. Run inventory checks (see below).
2. Present a summary table.
3. If problems detected (broken links, duplicates, missing links), highlight them.
4. Use AskUserQuestion to ask the user what action to take.

## Inventory

Run these checks and present results as a summary table (skill name | source location | symlink locations | status):

```bash
# Source skills
ls ~/.agents/skills/

# Commands symlinks
ls -la ~/.claude/commands/

# Skills symlinks
ls -la ~/.claude/skills/

# Broken symlinks
find ~/.claude/commands/ ~/.claude/skills/ -xtype l

# Source files outside .agents/skills/ (should be symlinks)
find ~/.claude/commands/ ~/.claude/skills/ -not -type l -name "SKILL.md"

# Skills without any symlink
# Compare: ls ~/.agents/skills/ vs readlink of all symlinks in commands/ and skills/

# Other directories that might contain skills to migrate
ls ~/.cc-switch/skills/ 2>/dev/null
ls ~/.codex/skills/.system/ 2>/dev/null
```

Status values:
- **ok** — source in .agents/skills/ + valid symlink(s)
- **broken** — symlink exists but target missing
- **missing** — source exists but no symlink (invisible to Claude Code)
- **duplicate** — source file in commands/ or skills/ instead of symlink
- **orphan** — source outside .agents/skills/ (needs migration)

## Actions (selected by user after inventory)

### link

Add a symlink for a skill that exists in `~/.agents/skills/` but has no symlink (status = missing).

1. Read the skill's SKILL.md frontmatter.
2. If it has `argument-hint` or description mentions "/xxx" invocation, suggest `commands/`. Otherwise suggest `skills/`.
3. Create symlink: `ln -s /home/me/.agents/skills/<name> ~/.claude/commands/<name>` or `ln -s /home/me/.agents/skills/<name> ~/.claude/skills/<name>`
4. Verify with `ls -la` and `readlink`.

### unlink

Remove a symlink without deleting the source skill.

1. Verify it's a symlink with `readlink`.
2. Remove: `rm ~/.claude/commands/<name>` or `rm ~/.claude/skills/<name>`
3. Verify source still exists in `~/.agents/skills/`.

### remove

Delete a skill entirely: source file + all symlinks.

1. Show all symlinks pointing to this skill.
2. Ask for confirmation. Show exactly what will be deleted.
3. Delete symlinks first, then source: `rm -rf ~/.agents/skills/<name>`
4. Verify deletion.

### migrate

Move a skill from another directory into `~/.agents/skills/` and set up symlinks.

1. If same-name skill already exists in `.agents/skills/`, ask whether to overwrite or skip. Show diff.
2. Move source to `~/.agents/skills/<name>`.
3. Create symlink (same logic as link action).
4. Verify.

### repair

Fix all broken symlinks and add missing links.

1. For broken links: ask whether to recreate or delete.
2. For missing links: ask whether to add symlink (suggest commands/ or skills/ based on frontmatter).

## Rules

- Never delete anything without explicit confirmation.
- Always verify with `ls -la` or `readlink` after changes.
- Never modify `.codex/skills/` — that's Codex's internal territory.
- Source files must only live in `~/.agents/skills/`. Source files found elsewhere should be flagged as duplicates/orphans and offered for migration.
- Use absolute paths for symlinks: `ln -s /home/me/.agents/skills/<name>` (not relative).