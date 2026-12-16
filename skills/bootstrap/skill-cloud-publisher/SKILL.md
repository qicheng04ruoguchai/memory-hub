---
name: skill-cloud-publisher
description: 用于将本地、GitHub 或云盘中的 Markdown Skill 校验脱敏后，按功能域发布或更新至 Notion System / Skills 原生技能库（is_skill: true），自动开启跨客户端 MCP 自动发现并验证生效。
---

# Skill: 云端 Skill 校验与 Notion 绑定发布器 (`skill-cloud-publisher`)

> **适用场景**：当用户希望将本地仓库、GitHub 或云盘中的 Markdown Skill 文件批量或单个发布、更新并绑定到 Notion `System / Skills` 原生技能库，使其可被所有接入 Notion MCP 的 AI 客户端自动发现时调用。  
> **核心目标**：实现**“云端 Notion 唯一真相源、本地零冗余维护”**，并确保每个上架 Skill 均通过命名、隐私与跨端发现核验。

---

## 一、上架前四项强制预检

在调用 Notion 写入工具前，对每个待发布 Skill 执行以下检查：
1. **查重判断（严禁重复建行）**：先用 `rows` 模式查询 `System / Skills` 数据源（`collection://<SKILLS_DS_ID>`），按 `技能名称` 查重——若已存在同名 Skill，改为**原地更新**（`update_page`），绝不重复新建。
2. **命名与去版本号检查**：统一使用简洁英文 slug（如 `memory-sync-approval`），去除 frontmatter 或标题中多余的 `v*` / `version:` 版本号，修正拼写笔误。
3. **触发描述检查**：确保具备清晰、高信噪比的 `描述`（说明何时触发、输入与产出），否则无法开启 `use_in_connected_agents`。
4. **隐私最小化检查**：按 `01 Scope and Privacy` 扫描，确保 Skill 正文不含真实姓名、地理/院校/企业标识或含用户名的个人本地路径。

---

## 二、标准绑定与启用流程

1. **确认功能域分类（`Category`）与标签**：
   - 将 Skill 精准归入 `Research`、`Presentation`、`Writing`、`Coding`、`Analysis`、`Governance` 或 `General`；
   - 若需要新增多选标签，先通过 `update_data_source` 补充选项。
2. **写入或更新原生 Skill（`is_skill: true`）**：
   - 新建时调用 `notion-create-pages` 并设置 `is_skill: true`；已有项则更新正文与属性；
   - 同步写入 `Status = Active`、`Source` 与 `Last Verified`（当天日期）；通用 Skill 不绑定具体 `Project`。
3. **开启云端跨端自动发现**：
   - 调用 `notion-update-skill-settings`，设置 `enabled: true`、`use_automatically: true`、`use_in_connected_agents: true`。
4. **端到端实测验证**：
   - 调用 `notion-get-enabled-skills` 核实新发布/更新的 Skill 已出现在返回列表中且触发描述准确；
   - 向用户返回验收表（Skill 名称 / `Category` / 精确页面 ID / 页面链接 / 自动发现状态）。
