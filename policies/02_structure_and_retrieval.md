# 02 Structure and Retrieval

## 正式目录
以下为标准结构（方括号标识对象类型，不属于名称；未标注的对象为页面）：

- **System**
  - `Policy`：本组七页规则，按 `00` 至 `06` 编号。
  - `Index`：可选精确 ID 导航总表。为空时以本页为准。
  - `Templates`：经批准的静态输出模板。
  - `Changelog`：规则或结构修订记录。
  - `Skills [数据库]`：云端原生 AI Agent Skills 总库（`is_skill: true`，按 `Category` 功能域分化）。
- **Personal**
  - `Profile`、`Preferences`、`Thinking Style`、`Knowledge Level`、`Long-Term Goals`、`Working Habits`。
- **Shared**
  - `Principles`：`Research`、`Coding`、`Writing`、`Presentation` 四个子页。
  - `Knowledge [数据库]`：可跨项目复用的稳定知识与理论底座。
  - `Projects [数据库]`：一个项目一条记录，记录正文承载项目详情与子页。
  - `Experience [数据库]`：带适用条件的跨项目实践经验。
  - `Memoranda`：共享备忘录目录，按项目或主题建子页，存放原始备忘与未审定灵感，严禁 AI 自动并入正式项目主线。
- **Review**
  - `Review Queue [数据库]`：未决提案、待验证假设和冲突。

## 数据库通用字段
四业务库统一使用：`Title`、`Type`、`Status`、`Source`、`Created Time`、`Last Edited`、`Evidence`、`Tags`、`Last Verified`；除 `Projects` 外另设 `Project`（单向关联 `Projects`）。

- `Type`：`Fact`、`Preference`、`Principle`、`Decision`、`Inference`、`Hypothesis`、`Experience`、`Project`。
- `Status`：`Pending`、`Active`、`Disputed`、`Superseded`、`Archived`、`Rejected`。
- `Source`：`User`、`ChatGPT`、`Gemini`、`Claude`、`Codex`、`Antigravity`、`Claude Code`、`Literature`、`Experiment`、`Other`。

## 检索原则
- 优先使用 `rows` 模式（按 `Status`、`Project` 或 `Last Edited` 过滤）或直接按精确 ID `fetch`，避免消耗受限的 SQL 查询额度。
- 优先读取 `Active` 且适用于当前条件的记录；空库、权限不足、未检索到与已确认不存在应分别说明，禁止按猜测补齐空页。
