# Skill Manager

[English](README.md) | [简体中文](README.zh-CN.md)

一个 Claude Code or Codex 技能管理工具，用于统一管理分散在不同目录中的技能。自动盘点、链接、解除链接、迁移、删除、修复——一条命令搞定。

## 功能

多个 AI 编码工具（Claude Code、Codex、cc-switch）各自把技能存到不同目录，导致重复和版本不一致。Skill Manager 将所有技能源文件统一到 `~/.agents/skills/`，通过符号链接指向对应的发现路径。

**核心流程：** 调用 `/skill-manager` → 自动盘点 → 选择操作。

### 操作

| 操作 | 说明 |
|------|------|
| **inventory** | 每次调用都自动执行。列出所有技能，检测坏链接、重复、缺失链接。 |
| **link** | 给已有技能在 `~/.claude/commands/` 或 `~/.claude/skills/` 添加符号链接。 |
| **unlink** | 只删符号链接，保留源文件。 |
| **remove** | 彻底删除技能（源文件 + 所有符号链接），需要确认。 |
| **migrate** | 从其他目录迁移技能到 `~/.agents/skills/` 并建立符号链接。 |
| **repair** | 修复坏链接、补缺失链接。 |

## 目录模型

```
~/.agents/skills/          ← 源文件（唯一副本）
  ├── commit/
  ├── drawio-skill/
  ├── docx/
  └── ...

~/.claude/commands/        ← 符号链接（slash 调用 + 自动触发）
  ├── commit → ~/.agents/skills/commit
  └── ...

~/.claude/skills/          ← 符号链接（仅自动触发）
  ├── docx → ~/.agents/skills/docx
  └── ...
```

关键点：`commands/` 同时支持 slash 调用和自动触发。`skills/` 只支持自动触发。把技能放在 `commands/` 就同时拥有两个入口。

## 仓库结构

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

## 安装

将技能目录复制到 agents skills 路径，并在 Claude Code 的 commands 目录创建符号链接：

```bash
mkdir -p ~/.agents/skills
cp -a skills/skill-manager ~/.agents/skills/

# Slash 调用（commands/ = slash + 自动触发）
ln -s ~/.agents/skills/skill-manager ~/.claude/commands/skill-manager
```

安装后，在 Claude Code 中使用 `/skill-manager`，或说"查看技能"/"管理技能"自动触发。

## 环境要求

- Claude Code，支持 `AskUserQuestion` 交互式文件选择。
- 无外部依赖——仅使用 shell 命令（`ls`、`ln`、`rm`、`find`、`readlink`、`diff`）。

## 许可证

MIT