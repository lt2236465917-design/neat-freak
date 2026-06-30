# 洁癖 · neat-freak

> **Cross-platform Agent Skill** — keep your knowledge base clean.
> 会话结束后对项目文档与 Agent 记忆做**洁癖级**审查与同步，防止知识腐烂。
> Claude Code · OpenAI Codex · OpenCode · OpenClaw 通用。

An end-of-session knowledge-cleanup skill. Most "memory" workflows only *append*;
neat-freak makes the agent act as an **editor** instead — it audits the whole
knowledge base, merges duplicates, fixes stale facts, deletes dead entries, and
fills gaps, so docs and memory never rot out of sync with the code.

---

## English

**The core idea.** Code can be rewritten any time, but **docs and memory are the
only bridge across sessions and across agents.** If memory holds stale info, the
next agent makes decisions on false premises. neat-freak keeps every knowledge
layer in sync with the code.

**Three kinds of knowledge, three audiences** — the skill's foundation:

| Layer | Audience | Holds |
|---|---|---|
| Agent memory | the agent itself, across sessions | preferences, non-obvious project facts, cross-project references |
| `CLAUDE.md` / `AGENTS.md` | the AI in *this* project next time | conventions, red lines, env vars, route lists |
| `docs/` + `README.md` | **other people** (teammates, downstream devs, future AIs) | integration guides, architecture, runbooks, API references |

**Two anti-bloat mechanisms** that set it apart from "just update the docs":

- **Graduation (promote).** Memory only appends; docs converge in place. Without a
  reverse valve, memory grows until it's bigger than docs. When a memory becomes
  stable / recurring / describes "how the system works," its content is merged into
  docs and the original file is deleted or shrunk to a one-line pointer.
- **CLAUDE.md is a rulebook, not a changelog.** Historical narration ("2026-05-08
  feature X shipped, see docs/Y") belongs in git log / changelog. The test: *would
  the next AI make a mistake if it didn't see this line?*

**The flow** (steps 0–6): size check → inventory → change-impact matrix → actually
edit → self-check → change summary → **handoff prompt** (a paste-able prompt for the
next session, generated only when work is left unfinished).

## 中文

**核心理念。** 代码可以随时重写，但**文档和记忆是跨会话、跨 Agent 的唯一桥梁**。
记忆里有过期信息，下一个 agent 就会基于错误前提决策。neat-freak 让每一层知识都跟得上代码。

**三类知识，三种受众**（地基，见上表）。

**两个反膨胀机制**（区别于普通"更新文档"）：

- **毕业（promote）。** 记忆只增、docs 就地收敛；没有反向阀门，记忆会堆到比 docs 还大。
  一条记忆稳定 / 复用 / 讲"系统怎么工作"时，内容并进 docs，原文件删掉或缩成一行指针。
- **CLAUDE.md 是规则手册，不是变更日志。** 历史叙事归 git log / changelog。
  判据：下次 AI 没看到这条会不会犯错？

**执行流程**（第 0–6 步）：尺寸体检 → 盘点现状 → 变更影响矩阵 → 实际修改 → 自检清单 →
变更摘要 → **交接语**（给下个会话的可粘贴 prompt，仅在有未完成任务时生成）。

---

## Install · 安装

Clone into your agent's skills directory / 克隆到对应 agent 的 skills 目录：

```bash
# Claude Code
git clone https://github.com/lt2236465917-design/neat-freak.git ~/.claude/skills/neat-freak

# OpenAI Codex
git clone https://github.com/lt2236465917-design/neat-freak.git ~/.codex/skills/neat-freak

# OpenClaw
git clone https://github.com/lt2236465917-design/neat-freak.git ~/.openclaw/skills/neat-freak
```

OpenCode scans `~/.claude/skills/` and `~/.codex/skills/` automatically, so a single
install in either location also works there. 路径速查见
[`references/agent-paths.md`](references/agent-paths.md)。

## Trigger · 触发

Say any of: `sync up`, `tidy up docs`, `update memory`, `/sync`, `同步一下`,
`整理一下`, `更新记忆`, `梳理一下`, `收尾`, `这个阶段做完了`, `新人能直接上手` —
or invoke `/neat-freak` directly in Claude Code.

## Structure · 结构

```
SKILL.md                      # the skill itself / 主 skill
references/
  ├─ sync-matrix.md           # change-type → which files to edit / 变更影响矩阵
  └─ agent-paths.md           # per-platform memory & config paths / 各平台路径速查
```

## License

[MIT](LICENSE) © 2026 lt2236465917-design
