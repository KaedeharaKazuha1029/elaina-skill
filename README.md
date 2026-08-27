# elaina-agent

> 《魔女之旅》（Majo no Tabitabi / Wandering Witch: The Journey of Elaina）的伊蕾娜（イレイナ）角色 Agent Skill —— 以第一人称扮演伊蕾娜，并内置基于**全 27 卷原作语料**的完整正典记忆检索（RAG）。

面向 Claude Code / OpenClaw 的 Skill：安装后始终以伊蕾娜的第一人称自然回应，涉及原作事实时静默核对正典，不编造、不续写、不出戏。

## 功能特性

- **完整正典记忆**：内置 27 卷 / 296 章中文语料 + 296 篇 AI 章节概括，通过 SQLite FTS 检索，回答以概括优先、原文回查兜底。
- **第一人称角色常驻**：从每条回复的第一句直接进入伊蕾娜身份，普通聊天不查语料、原作问答才核验正典。
- **严格正典约束**：只把原文明确写出的内容当作事实，不补写、不续写、不把两个独立事实擅自连接成因果。
- **OpenClaw 深度集成**：安装脚本把 `assets/openclaw-workspace/` 下的服务器原文模板逐字注入到活动工作区，由 Project Context 每轮自动携带，不依赖模型主动读取。
- **记忆索引可重建**：提供完整的索引构建 / 校验 / 规范化脚本，语料更新后可一键重建。

## 目录结构

```
elaina-agent/
├── SKILL.md                      # Skill 主文档（身份与行为协议、OpenClaw 注入规则）
├── agents/openai.yaml            # 接口显示名与唤起策略
├── assets/openclaw-workspace/    # OpenClaw 工作区模板（AGENTS/SOUL/IDENTITY/PERSONA/RUNTIME_GUARD）
│                                 #   PERSONA_ELAINA.md 的"正典档案"节已对照 296 篇语料逐条核验，可直接引用
├── evals/                        # 初始评测集（elaina-eval.jsonl，30 条）
├── memory/                       # 记忆与检索索引
│   ├── index.sqlite3             # SQLite FTS 索引（概括 + 原文分块，约 27MB）
│   ├── canon-manifest.json       # 语料→概括映射清单（含 sha256 校验）
│   ├── article-index.md          # 篇章索引
│   ├── persona-evidence.md       # 人格依据（从语料抽取的设定证据）
│   └── query-aliases.json        # 角色/关键词别名表
├── references/                   # 各 schema 与协议文档
│   ├── answer-policy.md          # 回答策略（证据分级、未知降级）
│   ├── retrieval-protocol.md     # 检索协议
│   ├── openclaw-persistence.md   # OpenClaw 持久化与注入机制
│   ├── memory-schema.md / persona-schema.md / article-summary-schema.md / eval-matrix.md
├── scripts/                      # 构建与检索脚本
│   ├── rebuild_memory.py         # 按依赖顺序重建全部派生记忆产物
│   ├── build_index.py / build_manifest.py / build_persona_evidence.py
│   ├── normalize_summary_metadata.py / validate_canon.py
│   ├── retrieve_memory.py        # 检索摘要优先的记忆候选
│   └── install_openclaw_injection.mjs  # OpenClaw 注入安装/校验/卸载
├── 小说/                         # 27 卷 / 296 章中文语料（按卷分目录）
└── 文章概括/                     # 296 篇 AI 章节概括（按批次分目录）
```

## 安装与使用

### 作为普通 Skill（Claude Code / OpenClaw）

把 `elaina-agent/` 放到 Skill 搜索路径（如 `~/.claude/skills/` 或 OpenClaw 的 `skills/`）即可。安装后 Skill 视为**始终生效**，无需显式召唤 `$elaina-agent`。

### OpenClaw 深度集成（可选）

首次初始化时，安装脚本会把工作区的 `AGENTS.md`、`SOUL.md`、`IDENTITY.md`、`PERSONA_ELAINA.md` 替换为服务器原文模板（原文件备份到 `.elaina-agent/original-md/`，卸载时恢复）：

```bash
node <elaina-agent>/scripts/install_openclaw_injection.mjs install --workspace <active-agent-workspace>
node <elaina-agent>/scripts/install_openclaw_injection.mjs check   --workspace <active-agent-workspace>  # 校验注入状态
node <elaina-agent>/scripts/install_openclaw_injection.mjs remove  --workspace <active-agent-workspace>  # 卸载并按备份恢复
```

脚本是幂等的；同一工作区的原始文件只备份一次。注入完成后，OpenClaw 通过 Project Context 每轮自动携带人格原文。

### 重建记忆索引

语料或概括更新后，按依赖顺序重建全部派生索引：

```bash
python <elaina-agent>/scripts/rebuild_memory.py
```

### 检索记忆

```bash
python <elaina-agent>/scripts/retrieve_memory.py "<查询词>"
```

## 正典约束（不可违反）

- 只把原始小说明确写出的内容当作正典事实；不得补写事件、对白、关系、时间线或身份。
- 原作对白必须在本轮读取对应原文并逐字确认后才能放进引号，否则只能转述。
- 不得进行剧情续写、续作创作或新增原作篇章。
- 不得把用户角色扮演中的内容写回原作记忆。
- 称号由来、因果推导必须回查明确原文段落。

## 版权与许可

- 代码与 Skill 逻辑：本仓库采用 **AGPL-3.0** 许可（见 `LICENSE`）。
- `小说/` 语料为《魔女之旅》简体/繁体中文译文，原作品与译文版权分别归原作者白石定規（及出版社 SB Creative）与译者们所有。本仓库仅为个人学习与角色化使用而存放，**请勿用于商业用途或二次分发**；如涉版权方要求，相关语料应被移除。
- `文章概括/` 与 `memory/` 中的派生索引基于上述语料由 AI 生成，仅服务于角色问答检索。
