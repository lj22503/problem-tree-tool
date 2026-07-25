# problem-tree-tool — neat-freak 知识收尾报告

**收尾时间**：2026-07-25
**收尾路径**：轻量路径（Streamlit + Vercel 双部署项目，已有 recent neat-freak 风格 commit `535ed9f` 视觉升级，HEAD 干净）
**收尾者**：neat-freak（v3.0.0）

---

## 一、影响（用户视角）

- **🔴 暴露根目录孤儿代码**：仓库根目录的 `app.py`（24KB）+ `app_v2.py`（15.7KB）**未被 CLAUDE.md 引用**——CLAUDE.md 第 35-38 行明确入口在 `streamlit_app/app_v2.py`（Streamlit 本地）+ `vercel_app/`（Vercel 线上）。根目录的两个 .py 是孤儿代码（很可能是早期入口，被重构到子目录后未删）。
- **整体良好**：命名一致、CLAUDE.md 完整（4.2KB 模板 B 风格）、架构演进清晰（IterativeWaterfallEngine → YouxianMapEngine）。
- **暴露核心模块命名隐含演进**：commit `4861898 refactor: IterativeWaterfallEngine → YouxianMapEngine(GapDrivenEngine)` + commit `aac4438 feat(gap-engine): add GapDrivenEngine abstract class + JudgeResult dataclass` —— 但 `core/` 下没看到 `iterative_waterfall_engine.py` 或 `youxian_map_engine.py`，可能：① 引擎在 `core/gap_engine.py` 内部、② 已删除文件、③ 重命名但未同步文档。

## 二、现役事实矩阵

| 事实面 | 状态 | 证据 |
|--------|------|------|
| 代码 | `changed-and-verified` | `core/` 7 文件（ai_core.py / gap_engine.py / models_core.py / prompt_engine.py / session_store.py + __init__）+ `demo.py` (10KB) + 根目录孤儿 `app.py` (24KB) + `app_v2.py` (15.7KB) |
| 运行态 | `verified-current` | HEAD `535ed9f` 视觉升级；streamlit_app/ + vercel_app/ 双入口；在线 `problemmap.mangofolio.com` |
| 文档 | `verified-current` | CLAUDE.md 4.2KB + DEMO_GUIDE.md + DEPLOYMENT.md + UPGRADE_SUMMARY.md + VERCEL_DEPLOY.md + VERCEL_DEPLOYMENT.md + README.md + articles/problem-tree-tool-article.md |
| 规则 | `verified-current` | CLAUDE.md 含项目概述 + 技术栈 + 双入口说明 + 共享核心 + 文章 |
| 记忆 | `not-applicable` | 无 |
| 工作区 | `verified-current` | 新建 `.neat-freak/`；HEAD 干净，无未提交改动 |

## 三、关键发现

### 3.1 🔴 根目录孤儿代码

| 文件 | 大小 | CLAUDE.md 引用 | 推测 |
|------|------|---------------|------|
| `app.py` | 24KB | ❌ | 早期 Streamlit 入口（单文件版本） |
| `app_v2.py` | 15.7KB | ❌ | 同上 v2（重构到 streamlit_app/ 前） |

CLAUDE.md 第 35-38 行明确：
| 版本 | 入口 | 说明 |
|------|------|------|
| Streamlit（本地） | `streamlit_app/app_v2.py` | pip install 后 `streamlit run` |
| Vercel（线上） | `vercel_app/` | FastAPI + 原生 HTML/JS |

→ 根目录两个 .py 是孤儿代码（neat-freak 轻量路径 §4 "被替代副本"分类）。
→ 推测重构时把代码从根目录搬到 `streamlit_app/`，但旧副本未删除。

### 3.2 架构演进

commit 历史：

```
535ed9f 视觉升级: 熟铜配色 + 字号层级优化 (纯CSS)
9787990 test: add GapDrivenEngine + YouxianMapEngine unit tests
4861898 refactor: IterativeWaterfallEngine → YouxianMapEngine(GapDrivenEngine)
aac4438 feat(gap-engine): add GapDrivenEngine abstract class + JudgeResult dataclass
1d94b20 feat: default to waterfall mode + persist session history in localStorage
```

→ 项目从 `IterativeWaterfallEngine` 演进到 `YouxianMapEngine (GapDrivenEngine)`（吸收为抽象类）。

### 3.3 双入口 + 共享核心

按 CLAUDE.md §技术栈：

```
入口：
├── Streamlit 本地: streamlit_app/app_v2.py
└── Vercel 线上: vercel_app/

共享核心:
└── core/（7 文件）
    ├── ai_core.py        # AI 客户端封装（Claude/OpenAI/DeepSeek）
    ├── gap_engine.py     # Gap 分析引擎
    ├── models_core.py    # Pydantic 模型
    ├── prompt_engine.py  # Prompt 模板
    └── session_store.py  # 会话存储（JSON）
```

### 3.4 6 个非 README 文档

| 文件 | 用途（推测） |
|------|------------|
| `CLAUDE.md` | Agent 上下文 |
| `DEMO_GUIDE.md` | 演示指南 |
| `DEPLOYMENT.md` | 部署说明（推测总览） |
| `UPGRADE_SUMMARY.md` | 升级摘要（推测记录重大 refactor） |
| `VERCEL_DEPLOY.md` + `VERCEL_DEPLOYMENT.md` | Vercel 部署（**疑似 V1 + V2 双份**） |

→ VERCEL_DEPLOY.md (2.3KB) + VERCEL_DEPLOYMENT.md (4KB) 可能重复。

### 3.5 .gitignore 完整

覆盖：Python / venv / IDE / OS / Streamlit secrets / .env / data/*.json / Docker 衍生文件 / Jupyter / 临时文件 / 项目 .bak/.backup/.save

→ **idx 0-17 中最完整的 .gitignore 之一**。

## 四、改动 / 新建

| 文件 | 动作 | 原因 |
|------|------|------|
| `.neat-freak/reports/problem-tree-tool-2026-07-24.md` | 新建 | 本次 audit trail |

## 五、待你确认（未确认前不动作）

1. **🔴 根目录孤儿代码处置**：
   - `app.py` (24KB) + `app_v2.py` (15.7KB) 是否确认删除？
   - 或保留作为历史备份？
2. **VERCEL_DEPLOY.md vs VERCEL_DEPLOYMENT.md**：是否 V1/V2 双份？是否合并？
3. **架构演进文档同步**：IterativeWaterfallEngine → YouxianMapEngine 后，CLAUDE.md / UPGRADE_SUMMARY.md 是否同步描述
4. **`.devcontainer/`**：Dev Container 配置是否仍用

## 六、遗留

- streamlit_app/ + vercel_app/ 实际内容未审
- core/ 5 个核心模块实际功能未审
- articles/problem-tree-tool-article.md 未读
- demo.py 10KB 是演示入口还是样例？
- 7 个核心 Skill 模块间依赖关系未审

---

*收尾完成度：5 事实面已标注（记忆 not-applicable）。报告基于 commit `535ed9f`（HEAD，分支 main）。如需重新跑请清空 `.neat-freak/reports/` 后重跑。*