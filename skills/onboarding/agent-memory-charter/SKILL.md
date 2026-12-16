---
name: agent-memory-charter
description: 当用户接入新的 AI Agent 或客户端（如 Gemini、ChatGPT、Claude、Cursor、Codex、Antigravity 等）时调用，根据目标客户端的自定义指令字数限制与工具能力，自动生成适配该平台的 Memory Hub 读写约束与云端 Skill 加载指令。
---

# Skill: 新 AI Agent 自适应记忆规范生成器 (`agent-memory-charter`)

> **适用场景**：当用户启用新的 AI Agent、LLM 客户端或编程助手（如 ChatGPT、Gemini、Claude、Cursor、Codex、Antigravity、Claude Code 等）时，调用本 Skill 自动生成适配该平台字数限制、配置格式与工具能力的**自定义记忆限制命令（Custom Instructions / System Prompt / Agent Rules）**。  
> **核心目标**：确保任何新接入的 AI 工具都能以最小上下文成本正确连接用户的云端 Notion Memory Hub，严格遵守读写边界、隐私规范与云端 Skill 发现机制。

---

## 一、启动前确认输入（4 项）

1. **目标平台 / 客户端**：ChatGPT（Custom Instructions）、Gemini（Saved Info / Gems）、Claude（Preferences / Projects）、Cursor（Rules）、Codex / Antigravity / Claude Code（`AGENTS.md`）。
2. **字符或格式约束**：短文本上限（≤ 1,500 字符）、中等系统提示词（1,500–3,500 字符）或完整 Markdown 工程规则文件。
3. **Notion MCP 接入状态**：直连 Notion MCP（含精确 ID 检索与云端 Skill 拉取）或纯对话端（结构化导出与脱敏摘要）。
4. **主要用途侧重**：通用协作 / 科研主线 / 代码工程。

---

## 二、所有版本必须保留的 6 条不可删减内核

1. **唯一限域入口**：唯一长期记忆根页为 Notion Memory Hub（`<MEMORY_HUB_ROOT_ID>`）；优先通过 `System / Index`（`<INDEX_PAGE_ID>`）、精确 ID `fetch` 或数据库 `rows` 模式检索，严禁跨工作区漫游。
2. **云端 Skill 优先发现**：具备 Notion MCP 时，会话启动或接到标准工作流任务时优先调用 `notion-get-enabled-skills` 检查已启用的云端 Skill（`collection://<SKILLS_DS_ID>`），按需拉取执行。
3. **严格先审后写（L1–L4 分级）**：默认只读（L0）；所有写入、更新、删除或结构调整必须先在对话中给出拟变更差异清单，**未经用户明确批准严禁写入 Notion**。
4. **数据最小化与严格脱敏**：严禁写入直接/间接个人身份标识、地理位置、国籍、具体院校/机构/合作方名称、含用户名的路径及凭证；严禁允许跨条目推理还原个人所在地。
5. **显式结构化组织原则**：遵循 `Personal / Thinking Style`（`<THINKING_STYLE_PAGE_ID>`）的**从属 × 包含 × 先后**原则；不向正式主线自动并入 `Memoranda`；标题与规则严禁自行添加 `v*` 后缀。
6. **事实与假设分离**：严格区分已验证事实（`Fact`）、已生效决策（`Decision`）与待验证假设/计划（`Hypothesis` / `Pending`）；未读到不猜测补齐。

---

## 三、三档自适应生成模板
- **档位 A（紧致版 ≤ 1,500 字符）**：适配 ChatGPT Custom Instructions / Gemini Saved Info（参考 `templates/custom_instructions_compact.md`）。
- **档位 B（标准版 1,500–3,500 字符）**：适配 Claude Preferences / Projects / 通用 Agent（参考 `templates/custom_instructions_standard.md`）。
- **档位 C（工程规则版 Markdown）**：适配 Cursor / Codex / Antigravity / Claude Code（参考 `templates/AGENTS.md.template`），内置写前防冲突与超时先查重机制。

---

## 四、交付前自检清单
- [ ] 是否严格满足目标平台的字符数或格式要求？
- [ ] 6 条不可删减内核是否全部保留？
- [ ] 引用的 Memory Hub ID 已替换为用户真实 ID（或清晰标注待填占位符）？
- [ ] 生成的指令文本自身 100% 脱敏且无多余 `v*` 版本号后缀？
