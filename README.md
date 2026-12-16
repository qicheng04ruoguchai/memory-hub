# Memory Hub

> **Notion AI Memory** — 基于 Notion + MCP 的跨 AI Agent 共享长期记忆与云端 Skills 工具包

一套轻量、可治理、低 Token 消耗的个人/科研 AI 记忆体系：将 **Notion** 作为唯一云端真相源（Single Source of Truth），通过 **Notion MCP** 让 ChatGPT、Gemini、Claude、Cursor、Codex、Antigravity、Claude Code 等不同 AI 工具共享同一套结构化记忆与云端原生 Skills，告别多端上下文割裂与本地 Skill 副本漂移。

---

## 核心设计理念

1. **云端唯一真相源（Cloud-First Memory & Skills）**：长期记忆与可复用 Skills 统一存放在 Notion，开启 Notion 原生 `is_skill: true` 后，任何接入 Notion MCP 的客户端都能通过 `notion-get-enabled-skills` 自动发现并拉取，本地无需维护重复副本。
2. **增量水位线省 Token（Delta Watermark Sync）**：定时 Automation 不再全量扫描历史页面，而是仅按 `Last Edited > last_sync_at` 增量拉取变动页直接吸收形成最新上下文；单个长期同步对话即可闭环承载拉取（Pull）与写入（Push）。
3. **绝对人工审批门禁（Human-in-the-Loop）**：拉取默认只读（L0），任何写入、修改、删除或重构必须先生成《记忆同步审批单》并停机，**仅在用户明确批准后执行写入并回读核验**。
4. **隐私最小化与反推理链（Privacy & Anti-Inference）**：内置四级隐私审计规范（直接标识 → 显式地理/国籍 → 具名机构 → 跨条目间接地理位置推理链），在完整保留技术与实验数据的前提下切断身份与所在地推断链。
5. **显式结构化（从属 × 包含 × 先后）**：项目按 `Overview / State / Decisions / Experiments / References` 五章节组织，灵感备忘隔离在 `Shared / Memoranda`，未决假设与已完成事实严格分离。

---

## 仓库目录结构

```text
memory-hub/
├── README.md                                   # 本操作手册
├── .gitignore                                  # 默认忽略含真实 ID 的 *.local.yaml
├── config/
│   └── hub_ids.example.yaml                    # Notion 页面与数据源 ID 占位符模板
├── policies/                                   # 通用脱敏版 Memory Hub 治理规则（00–06）
│   ├── 00_start_here.md
│   ├── 01_scope_and_privacy.md
│   ├── 02_structure_and_retrieval.md
│   ├── 03_write_and_approval.md
│   ├── 04_evidence_and_conflicts.md
│   ├── 05_projects_and_handoff.md
│   ├── 06_governance.md
│   └── thinking_style_template.md
├── skills/                                     # 按功能域分目录组织的 5 个核心 Skill
│   ├── bootstrap/
│   │   ├── memory-hub-bootstrap/SKILL.md       # 一键从零搭建 Notion Memory Hub 骨架
│   │   └── skill-cloud-publisher/SKILL.md      # 校验脱敏并绑定 Skill 至 Notion 云端技能库
│   ├── onboarding/
│   │   └── agent-memory-charter/SKILL.md       # 为新 AI 客户端生成自适应自定义记忆指令
│   └── governance/
│       ├── memory-sync-approval/SKILL.md       # 单对话双向增量记忆同步（Pull + 审批 Push）
│       └── memory-privacy-audit/SKILL.md       # 日常增量 + 全量隐私与间接推理链定期审计
└── templates/                                  # 多端自定义指令与页面模板
    ├── custom_instructions_compact.md          # ≤1,500 字（ChatGPT / Gemini）
    ├── custom_instructions_standard.md         # 1,500–3,500 字（Claude / 通用 Agent）
    ├── AGENTS.md.template                      # 工程代码 Agent（Cursor / Codex / Antigravity）
    ├── project_card_template.md                # 五章节项目主卡模板
    └── system_index_template.md                # System / Index 精确 ID 检索总表模板
```

---

## Notion Memory Hub 架构总览

```text
Memory Hub (<MEMORY_HUB_ROOT_ID>)
├── System/
│   ├── Policy/            (00 Start Here ~ 06 Governance)
│   ├── Index              (精确 ID 检索总表)
│   ├── Templates          (静态输出模板)
│   ├── Changelog          (规则与结构变更日志)
│   └── Skills [数据库]     (Notion 原生 Skills 总库，按 Category 分化 + By Category 看板)
├── Personal/              (Profile / Preferences / Thinking Style / Knowledge Level / Long-Term Goals / Working Habits)
├── Shared/
│   ├── Principles/        (Research / Coding / Writing / Presentation)
│   ├── Projects [数据库]   (一项目一行，五章节 + 编号实验子页)
│   ├── Knowledge [数据库]  (跨项目稳定知识与理论底座)
│   ├── Experience [数据库] (带适用条件的跨项目实践经验)
│   └── Memoranda/         (隔离备忘录区，严禁 AI 自动并入正式主线)
└── Review/
    └── Review Queue [数据库] (未决提案、待验证假设与冲突)
```

---

## 快速上手（5 步落地指南）

### Step 1：连接 Notion MCP 并创建空白根页
1. 在你的主力 AI 客户端（Antigravity / Claude / Cursor / Codex 等）中启用并登录官方 **Notion MCP**。
2. 在 Notion 中新建一个空白页面，命名为 `Memory Hub`，复制其页面 ID（`<MEMORY_HUB_ROOT_ID>`）。

### Step 2：一键搭建 Memory Hub 骨架（`memory-hub-bootstrap`）
将本仓库中的 `skills/bootstrap/memory-hub-bootstrap/SKILL.md` 与 `policies/` 交给已连接 Notion MCP 的 Agent，并发送：
> 请按照 `memory-hub-bootstrap` 规范，在 Notion 空白根页 `<MEMORY_HUB_ROOT_ID>` 下搭建完整 Memory Hub 结构与五大数据库，并将所有生成的精确 ID 回填到 `System / Index`。

完成后，将输出的真实 ID 复制到 `config/hub_ids.local.yaml`（该文件已被 `.gitignore` 忽略，不会误提交至 Git）。

### Step 3：将 Skills 绑定到 Notion 云端（`skill-cloud-publisher`）
使用 `skills/bootstrap/skill-cloud-publisher/SKILL.md`，将 `skills/` 目录下需要的 Skill 一键上架至 Notion `System / Skills` 数据库：
- 每个 Skill 自动以 `is_skill: true` 创建，按 `Category`（`Governance` / `Research` / `Presentation` / `Coding` / `Writing` / `Analysis` / `General`）分组；
- 自动开启 `enabled`、`use_automatically` 与 `use_in_connected_agents`；
- 通过 `notion-get-enabled-skills` 验证生效后，所有接入同一 Notion MCP 的客户端即可自动发现并调用，无需在本地重复存放。

### Step 4：为其他 AI 客户端生成自定义记忆命令（`agent-memory-charter`）
每当你启用新的 AI 工具时，直接调用云端 Skill `agent-memory-charter`（或参考 `templates/`）：
- **ChatGPT / Gemini**：选用紧致版（`templates/custom_instructions_compact.md`，≤ 1,500 字符）；
- **Claude / 通用对话端**：选用标准版（`templates/custom_instructions_standard.md`）；
- **Cursor / Codex / Antigravity / Claude Code**：选用工程规则版（`templates/AGENTS.md.template`）。

### Step 5：配置长期定时 Automation（共享同步 + 隐私体检）
1. **单对话长期双向记忆同步（推荐每日或每 2–3 天一次）**：
   - 在主力客户端新建一个长期 Automation 对话，绑定云端 Skill **`memory-sync-approval`**；
   - 每次触发自动按 `Last Edited > last_sync_at` 增量拉取变动页吸收最新记忆（不扫旧页、省 Token），其他项目对话直接读取该上下文即可自然共享；有本端新进展时输出《记忆同步审批单》并强制停机，等你确认后再写入。
2. **定期隐私与反推理链巡检（推荐每周增量 + 每月全量）**：
   - 在主力客户端配置定时 Automation，绑定云端 Skill **`memory-privacy-audit`**；
   - 日常仅扫描 `Last Edited > last_audit_at` 的新增/修改页，定期排查 Level 1–4 隐私风险与间接地理位置推理链，经你审批后执行最小化脱敏。

---

## 核心 Skill 一览

| 目录 | Skill 名称 | 用途 |
| --- | --- | --- |
| `skills/bootstrap/` | `memory-hub-bootstrap` | 从空白 Notion 根页一键搭建完整 Memory Hub 骨架与 5 大数据库并回填 ID |
| `skills/bootstrap/` | `skill-cloud-publisher` | 校验脱敏并将 Markdown Skill 绑定至 Notion 云端 `System / Skills` 且开启跨端自动发现 |
| `skills/onboarding/` | `agent-memory-charter` | 按目标 AI 客户端字数限制与工具能力，自动生成自适应自定义记忆限制命令 |
| `skills/governance/` | `memory-sync-approval` | 单对话双向增量记忆同步（Delta Pull 自动吸收 + 人工审批 Push 写入） |
| `skills/governance/` | `memory-privacy-audit` | 日常增量 + 全量隐私合规审计，拦截直接标识与跨条目间接地理位置推理链 |

---

## 安全与使用约定
- 本仓库所有文件均使用 `<...>` 通用占位符，不含任何真实 Notion ID、个人身份信息或本地敏感路径。
- 请勿将 `config/hub_ids.local.yaml` 提交至远程仓库。
- 规则与标题演进遵循 `policies/06_governance.md`，直接覆盖更新并在 `System / Changelog` 记录变更，不添加多余 `v*` 版本号后缀。
