# yeye-skill-yeye-plugin-dev

> Orca 侧边栏插件（yeye-dev-tools / yeye-agent-router）开发、避雷、Worker/Panel 通信清洗、自建 hx-api 鉴权、无感 UI 规范与热重载实测验收手册。适用于开发、调试、重构或发布夜夜系列 Orca 本地插件。

## 简介与适用场景

本仓库为夜夜原创 AI Skill **$slug** 的独立源码仓库（Single Source of Truth）。完整执行规范、铁律与步骤定义请直接查阅根目录的 [SKILL.md](./SKILL.md)。

## 目录结构

```text
SKILL.md
```

## 安装与使用

1. **通过 Orca 插件安装（推荐）**：在右侧边栏打开「夜夜 Agent 工作台 → Skill 管家」，粘贴本仓库地址即可一键安装并同步到本机全部 Agent（Antigravity / Codex / Claude / WorkBuddy / OpenCode）。
2. **手动克隆安装**：将本仓库克隆至对应 Agent 的 skills/yeye-plugin-dev 目录，对话中通过 `slug` 触发使用。