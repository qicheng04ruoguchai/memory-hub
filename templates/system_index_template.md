# System / Index（精确 ID 检索总表模板）

> **检索约定**：优先使用 `rows` 模式（按 `Status`、`Project` 或 `Last Edited` 过滤）或直接按下方精确 ID `fetch`，避免消耗受限的 SQL 查询额度。

## 核心入口总表

| 层级与条目 | 定位与包含内容 | 精确页面 / 数据源 ID | 读取建议 |
| --- | --- | --- | --- |
| **Memory Hub 根页** | 顶层限域锚点 | `<MEMORY_HUB_ROOT_ID>` | 限域检索根 |
| **System / Skills** | 云端原生 Agent Skills 总库（按 `Category` 分化） | DS: `collection://<SKILLS_DS_ID>` | `notion-get-enabled-skills` |
| **Shared / Projects** | 项目总库（一项目一行，五章节结构） | DS: `collection://<PROJECTS_DS_ID>` | `rows` 模式 |
| └ `<Project-Code>/` | 示例项目主卡 | `<PROJECT_PAGE_ID>` | 必读首站 |
| **Shared / Knowledge** | 跨项目稳定知识与理论底座 | DS: `collection://<KNOWLEDGE_DS_ID>` | `rows` 模式 |
| **Shared / Experience** | 带适用条件的跨项目实践经验 | DS: `collection://<EXPERIENCE_DS_ID>` | `rows` 模式 |
| **Shared / Memoranda** | 隔离备忘录区（严禁 AI 自动并入正式主线） | `<MEMORANDA_PAGE_ID>` | 仅作灵感参考 |
| **Review / Review Queue** | 未决提案、待验证假设与冲突 | DS: `collection://<REVIEW_QUEUE_DS_ID>` | `rows` 模式 |
