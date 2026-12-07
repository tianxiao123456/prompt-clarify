# prompt-clarify · 提示词澄清改写

Clarify-first skill that turns vague prompts into structured briefs, then recommends matching agent skills (GitHub-first).

把模糊、残缺的用户提示词，先**提问澄清并等待回答**，再改写成结构化简报，并推荐匹配的公开 agent skills / 仓库（表内命中优先；没有合适项再上网搜，**优先 GitHub**）。

## Install

Copy `SKILL.md` into your agent’s skills folder (Claude Code, Codex, Cursor, and similar). Companion files are optional at runtime:

| File | Role |
| --- | --- |
| `SKILL.md` | **Required** — portable skill (YAML `name` + `description` only) |
| `sources.md` | Research notes, long norms, DeepSeek findings |
| `self-test.md` | Clarify-first self-test cases |
| `coverage-check.md` | Coverage matrix (finalize record) |

```sh
# Example: Claude Code / skills CLI style (adjust to your agent)
mkdir -p ~/.agents/skills/prompt-clarify
cp SKILL.md ~/.agents/skills/prompt-clarify/
# optional
cp sources.md self-test.md ~/.agents/skills/prompt-clarify/
```

Or: `npx skills add` once published to a skills registry, if your agent supports it.

## Workflow (clarify-first)

1. **Read** the raw prompt and attachments.
2. **Ask** 3–7 clarifying questions → **stop and wait**. Do not invent answers or show a “preview” rewrite.
3. **Rewrite** a structured brief in the **same language** as the original (light or full). Fold in matching baked-in norms (text brief, web anti-slop, Apple-like product images, motion reverse-engineering, Chinese anti-AI tone).
4. **Recommend** ≤3–5 skills/repos from the compact tables (each row has a ≤20-character Chinese 备注 stating project fit). If nothing fits → search the web, **GitHub first**; label finds `新搜索到`. Never invent URLs. Label paid tools.

## Recommendation tables (summary)

- 提示词澄清 / 改写 / 技能推荐 (peers + catalogs)
- UI / 网页 / 动效
- 代码动画 / 插画 / 配色 / 声音 / 审查 / 渲染
- 图示 / 幻灯片 / 图像 / 视频 / 3D
- 后端 / API / 数据 / 基础设施 (FastAPI, Prisma, Nest, Spring, Django, auth, queues, Docker/K8s, …)
- 写作 / 工程 / 文档 / 网页数据 / 思考

## Non-goals

Jailbreaks, pasting long copyrighted guides or full HIG pages into the brief, auto-installing skills, guessing answers instead of clarifying, changing the user’s product intent while “improving” the prompt.

## License

MIT — see `LICENSE`. Third-party repos you recommend keep their own licenses; this skill only links them.

## Repo

https://github.com/tianxiao123456/prompt-clarify
