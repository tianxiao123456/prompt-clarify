# Coverage check — prompt-clarify (2026-12-08 Asia/Shanghai)

Verdict: **mostly covered → FINALIZE** (DRAFT markers removed from SKILL.md). Preferred id: `prompt-clarify` / 提示词澄清改写.

| Use range | Status | Notes |
| --- | --- | --- |
| Clarify-first Q&A (read → ask & wait → rewrite) | Covered | Workflow Steps 1–4 + Part A/B templates + self-test 0–8 |
| Multilingual match (reply in original language) | Covered | Explicit in Steps 1–3 and output template; image shots English exception |
| Vague UI / landing / anti-slop web brief | Covered | Baked anti-slop + taste/hallmark/Impeccable/OpenDesign/Scrolltide/Details |
| Apple HIG / cross-platform client UI | Covered | dickwu/apple-design-skill |
| Web Apple fluid motion / gestures | Covered | emilkowalski/skills (`apple-design`) |
| Liquid Glass React web | Covered | glisse |
| Apple-like product marketing images | Covered | Baked formula + Avoid: + self-test 5 |
| Motion reverse-engineering (video → HTML/CSS) | Covered | Verbatim Chinese template + self-test 6 |
| Code-drawn animation stack | Covered | Cryptowluha 20 (deduped in table; full list in sources) |
| Chinese writing anti-AI-tone | Covered | Baked bullets + lieflat-less-ai-tone |
| Engineering TDD / debug / review flow | Covered | obra/superpowers + superpowers-cn + mattpocock/skills |
| Codebase understanding | Covered | CodeGraph |
| Docs → Markdown | Covered | MarkItDown |
| Web crawl / dynamic pages → MD | Covered | Firecrawl |
| Diagrams / slides | Covered | archify, diagram-design, frontend-slides |
| Video edit / Remotion / Concat | Covered | Concat, Remotion, CCapture |
| 3D (agent CAD vs full DCC) | Covered | Forma + Blender |
| Image super-resolution | Covered | Real-ESRGAN |
| Prompt clarify/rewrite *peers* | Covered (new) | requirement-clarifier, deep-requirements-clarifier, prompt-improver, talki optimizer, prompt-refinery, prompt-architect |
| Product preflight / wrong-build prevention | Covered (new) | product-mode |
| Skill recommendation advisor | Covered (new) | skill-advisor + Step 4 GitHub-first search |
| Table miss → GitHub-first search | Covered | Step 4 protocol + self-test example 8 |
| Chinese computer-term misfires | Covered (new) | VibeSkill |
| Official agent skill catalogs | Covered (new) | openai/skills; anthropics via frontend-design + sources |
| Backend API / DB / auth / queues / deploy | Covered (new) | SKILL.md group「后端 / API / 数据 / 基础设施」— FastAPI, Prisma, Nest, Spring, Django, AuthStack, CRUDcraft, OrchestKit, youlai, agents-inc, magnus, AIWG deploy-gen |
| Jailbreak / safety bypass prompting | Covered (non-goal) | Explicit Non-goals |
| Full HIG / design-system paste | Covered (non-goal) | Recommend-don't-embed |

### Thin (acceptable, not blocking finalize)

| Area | Note |
| --- | --- |
| Non-English non-Chinese briefs | Language-follow rule exists; few self-tests beyond ZH/EN |
| Native Android Material / Windows Fluent | Point agents to GitHub search; no dedicated row |
| Audio/ASR training | Intentionally table-miss → search (self-test 8) |
| Exotic backend stacks (Elixir, Rails-only packs) | Thin | Use Step 4 GitHub-first search / sickn33 catalog |
| Legal/compliance prompt packs | Out of scope |

### Gaps (none material for finalize)

No material gaps for the skill’s stated job (clarify → rewrite → recommend). Further user refs can still be folded without reopening DRAFT unless they change the workflow.
