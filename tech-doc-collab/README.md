# Tech Doc Collaboration Skill

A Cursor skill for collaboratively writing technical documents (ERD, One Pager, RFC, Planning docs) through structured phases with built-in technical decision workflows and expert review.

一个 Cursor Skill，用于协作撰写技术文档（ERD、One Pager、RFC、规划文档），通过结构化阶段推进，内置技术选型对比流程和专家评审机制。

---

## Commands / 命令

| Command | Description | 说明 |
|---------|------------|------|
| `/start-doc` | Start a new document — enter context gathering phase | 开始新文档 — 进入上下文采集阶段 |
| `/outline` | View or adjust the current document outline | 查看或调整当前文档大纲 |
| `/decision` | Initiate a technical decision comparison for the current section | 对当前章节发起技术选型对比 |
| `/status` | Show progress: completed/pending sections, decisions, open questions | 查看进度：已完成/待写章节、已做决策、待确认事项 |
| `/extract` | Propose extracting a section into a standalone sub-document | 提议将当前章节抽取为独立子文档 |
| `/review` | Launch Expert Review — an independent AI reviewer reads only the document and gives structured feedback | 启动专家评审 — 独立 AI 审阅者仅读文档本身，输出结构化反馈 |
| `/finalize` | Enter closing phase (auto-triggers one review round), then output final file | 进入收尾阶段（自动触发一轮评审），产出最终文件 |

---

## Workflow / 流程

### Phase 0: Context Gathering / 上下文采集

Triggered by `/start-doc`. The skill collects:

通过 `/start-doc` 触发，采集以下信息：

- Document type / 文档类型 (ERD, One Pager, RFC, Planning)
- Background & goals / 背景与目标
- Non-goals / 非目标（明确不做什么）
- Audience / 读者（决定详细程度）
- Internal tools & terms / 内部工具和术语
- Reference docs / 参考文档
- Initial thoughts / 已有思路

### Phase 1: Outline / 大纲生成

Generates a document outline based on the type selected. Sections that likely involve technical decisions are marked with `[DECISION]`. User confirms before writing begins.

根据文档类型生成大纲模板，可能涉及技术决策的章节标记 `[DECISION]`。用户确认后才开始撰写。

### Phase 2: Section-by-Section Writing / 逐节撰写

For each section:

对每个章节：

1. **Ask first** — "What are your thoughts on this section?" / **先问** — "这部分你有什么想法？"
2. **Expand or propose** — Build on user's idea, or suggest 2-3 directions / **扩展或提议** — 基于用户想法扩展，或提出方向供选择
3. **Decision Flow** (if needed) — Present comparison table → user selects → record rationale / **技术选型**（如需要）— 对比表 → 用户选择 → 记录理由
4. **Review checkpoint** — Pause after each section for feedback / **章节审阅** — 每完成一节暂停等反馈
5. **Extract check** — If section grows too large, propose splitting / **拆分检查** — 章节过长则建议拆为独立文档

### Phase 3: Cross-Document Management / 跨文档管理

When multiple related documents exist, the skill keeps cross-references, terminology, and data schemas consistent.

当存在多个关联文档时，保持交叉引用、术语和数据格式一致。

### Phase 4: Expert Review / 专家评审

Triggered by `/review` or automatically during `/finalize`.

通过 `/review` 手动触发，或在 `/finalize` 时自动触发。

An independent AI subagent reviews the document as a domain expert. **The reviewer receives NO conversation history** — it reads only the document itself. This tests whether the document is self-contained: if the reviewer can't understand the background from the document alone, the document needs improvement.

一个独立的 AI 子代理作为领域专家评审文档。**评审者不会拿到对话历史** — 只读文档本身。这同时测试了文档的自洽性：如果评审者仅靠文档无法理解背景，说明文档需要补充。

Review dimensions / 评审维度：
- **A. Readability** / 可读性 — Is the document self-explanatory?
- **B. Completeness** / 完整性 — Are all goals covered?
- **C. Feasibility & Risk** / 可行性与风险 — Realistic timeline? Risks identified?
- **D. Technical Depth** / 技术深度 — Enough detail for implementation?
- **E. Suggestions** / 改进建议 — Prioritized as must-fix / should-fix / nice-to-have

### Phase 5: Finalization / 收尾

Consolidates open questions, roadmap checks, risk summary, decision log, and outputs the final Markdown file.

汇总待确认事项、检查落地计划、整理风险清单和决策日志，输出最终 Markdown 文件。

---

## File Structure / 文件结构

```
tech-doc-collab/
├── SKILL.md              — Main skill definition / 主文件：流程定义和命令
├── templates.md          — Outline templates per doc type / 各文档类型大纲模板
├── decision-template.md  — Decision comparison table format / 技术选型对比表格式
├── review-prompt.md      — Expert reviewer subagent prompt / 专家评审 prompt 模板
└── README.md             — This file / 本文件
```
