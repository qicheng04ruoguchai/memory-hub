---
name: memory-hub-bootstrap
description: 当用户在 Notion 新建空白根页并希望一键搭建完整的跨 Agent Memory Hub 架构（含 System/Policy 00-06、原生 Skills 数据库、Personal、Shared 三库与 Memoranda、Review Queue）并自动回填精确 ID 时调用。
---

# Skill: Memory Hub 一键建库与初始化 (`memory-hub-bootstrap`)

> **适用场景**：当用户在 Notion 中新建了一个空白根页，希望快速搭建完整的跨 Agent `Memory Hub` 目录结构、治理政策（`Policy 00–06`）、业务数据库与原生 `Skills` 数据库时调用。  
> **核心目标**：用最少交互自动化完成整套骨架搭建，并输出全部精确页面 ID 与 `collection://` 数据源 ID 供 `System / Index` 与本地配置使用。

---

## 一、前置输入确认
1. **目标根页 URL 或 ID**：用户已在 Notion 创建并授权给 MCP 的空白根页（`<MEMORY_HUB_ROOT_ID>`）。
2. **政策模板来源**：默认读取本仓库 `policies/` 目录下的 `00_start_here.md` 至 `06_governance.md` 与 `thinking_style_template.md`。
3. **写前确认**：先 `fetch` 根页确认其为空页或无同名冲突目录；若已存在同名子页，必须先向用户汇报并跳过已存在项，**严禁覆盖或重复创建**。

---

## 二、标准搭建顺序（严格按依赖关系执行）

### Step 1：创建四大顶层目录页
在 `<MEMORY_HUB_ROOT_ID>` 下按顺序创建 4 个子页：`System`、`Personal`、`Shared`、`Review`。

### Step 2：搭建 `System` 治理与技能底座
1. 在 `System` 下创建 4 个子页：`Policy`、`Index`、`Templates`、`Changelog`；
2. 在 `Policy` 下按顺序创建 7 个规则子页（`00 Start Here` 至 `06 Governance`），写入对应政策正文；
3. 在 `System` 下使用 `database_type: "skills"` 创建原生 **`Skills` 数据库**，并通过 `update_data_source` 增加字段：`Category`（`Research`/`Presentation`/`Writing`/`Coding`/`Analysis`/`Governance`/`General`）、`Status`、`Source`、`Last Verified`、`Project`，并新建按 `Category` 分组的 `By Category` 看板视图。

### Step 3：搭建 `Personal` 与 `Shared` 记忆空间
1. 在 `Personal` 下创建 6 个子页：`Profile`、`Preferences`、`Thinking Style`（写入显式结构化原则）、`Knowledge Level`、`Long-Term Goals`、`Working Habits`。
2. 在 `Shared` 下创建：
   - `Principles` 页面及 4 个子页（`Research`、`Coding`、`Writing`、`Presentation`）；
   - `Projects [数据库]`（统一字段：`Title`/`Type`/`Status`/`Source`/`Evidence`/`Tags`/`Last Verified`/`Created Time`/`Last Edited`）；
   - `Knowledge [数据库]`（同上 + `Project` 单向关联至 `Projects`）；
   - `Experience [数据库]`（同上 + `Project` 单向关联至 `Projects`）；
   - `Memoranda` 隔离备忘录页面（顶部附带严禁 AI 自动并入主线的隔离声明 Callout）。

### Step 4：搭建 `Review` 待审区
- 在 `Review` 下创建 `Review Queue [数据库]`（统一字段 + `Project` 单向关联至 `Projects`）。

### Step 5：自动回填与验收输出
1. 将所有新生成的精确页面 ID 与 `collection://` 数据源 ID 回填至 `System / Index`；
2. 为 `Skills` 数据库的 `Project` 关联字段绑定 `Shared / Projects` 数据源；
3. 向用户输出完整的 ID 映射验收表及可直接填入 `config/hub_ids.local.yaml` 的 YAML 片段。
