# Prompt-normalize research notes (DRAFT)

Short takeaways only. Do not paste long copyrighted pages into the skill.

## Official prompting guides

### OpenAI — Best practices for prompt engineering (Help Center)
- URL: https://help.openai.com/en/articles/6654000-best-practices-for-prompt-engineering-with-the-openai-api
- Also: https://developers.openai.com/api/docs/guides/prompt-engineering
- Takeaways:
  - Put instructions first; separate instructions from context with clear delimiters.
  - Be specific about context, outcome, length, format, and style.
  - Show the desired output format with examples (show + tell).
  - Prefer precise constraints over fluffy language (“3–5 sentences” vs “fairly short”).
  - Prefer positive instructions (what to do) over bare “don’t” lists.
  - Start zero-shot, add few-shot when format/edge cases need steering.
  - Outcome-first prompts with success criteria and stopping conditions beat over-prescribed step lists for strong models.

### Anthropic — Prompting best practices / overview
- URL: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Also: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview
- Takeaways:
  - Be clear and direct; treat the model like a capable new teammate who lacks your norms.
  - Specify output format and constraints; use numbered steps when order matters.
  - Add motivation/context for *why* a rule matters so the model can generalize.
  - Use 3–5 diverse, relevant examples; structure complex prompts with clear section boundaries (e.g. XML-style tags).
  - Give a role when tone/behavior should stay consistent.
  - Define measurable success criteria; allow “insufficient information” instead of inventing facts.
  - Break complex work into chained or scoped sub-prompts when one prompt would overload.

### Google Gemini — Prompt design strategies
- URL: https://ai.google.dev/gemini-api/docs/prompting-strategies (AI Studio mirror: https://aistudio.google.com/docs/prompting-strategies)
- Takeaways:
  - Clear, specific instructions; state constraints and response format explicitly.
  - Few-shot examples with consistent formatting improve reliability.
  - Add the context the model needs; do not assume it already has it.
  - Break complex tasks into components, chains, or parallel aggregates.
  - Iterate: rephrase, reorder, or add analogous examples when results miss.

## Distilled universal briefing checklist (for SKILL.md)
1. Role / stance (optional but useful for tone)
2. Goal / objective (one clear outcome)
3. Audience & use context
4. Inputs & known facts (what the agent already has)
5. Constraints (must / must-not, scope, tools, safety)
6. Output format (structure, length, language, deliverables)
7. Examples or reference artifacts (when format or quality bar is hard to describe)
8. Success criteria & stopping conditions
9. Open questions / labeled assumptions (never invent requirements)
10. Non-goals (what this request is *not*)

## Design / UI / motion skills found (verified HTTP 200 on GitHub API)

| Repo | When to recommend | URL |
| --- | --- | --- |
| dickwu/apple-design-skill | Apple-like UI/UX review or build; HIG; Liquid Glass; Flutter / RN / Tauri / Electron / native Apple clients; accessibility + craft audit | https://github.com/dickwu/apple-design-skill |
| anthropics/skills `frontend-design` | Distinctive web/UI art direction; avoid generic “AI slop” layouts; subject-driven visual identity | https://github.com/anthropics/skills/tree/main/skills/frontend-design |
| LottieFiles/motion-design-skill | Timing, easing, choreography, micro-interactions, motion personality (implementation-agnostic) | https://github.com/LottieFiles/motion-design-skill |
| pbakaus/impeccable | Broad frontend polish/critique/audit: hierarchy, type, color, motion, a11y, tokens | https://github.com/pbakaus/impeccable |
| emilkowalski/skills `apple-design` (+ `gestures`) | Web translation of Apple fluid interfaces: springs, gesture-driven sheets/drag, interruptible motion | https://github.com/emilkowalski/skills |
| (optional) deveshpunjabi/modern-frontend-skill | 2026 web stack aesthetics (OKLCH, View Transitions, scroll-driven CSS) when building polished marketing/product UI | https://github.com/deveshpunjabi/modern-frontend-skill |

### apple-design-skill local clone notes
- Path: `/workspace/prompt-normalize-research/apple-design-skill`
- Contains: `SKILL.md`, `README.md`, `AGENTS.md`, `GEMINI.md`, `.cursorrules`, `references/hig/*` (123 HIG pages), `references/cross-platform.md`, `references/code-audit.md`, `references/heritage.md`, `scripts/pull-hig.mjs`
- Install hint from README: `npx skills add dickwu/apple-design-skill`
- Role: design *reviewer* grounded in Apple HIG, not a full design-system embed for our prompt skill

## TODO for later revision
- [ ] Incorporate user-sent reference URLs when they arrive; re-distill checklist if they add new norms.
- [ ] Re-verify design-skill recommendation list against those links.
- [ ] Mark skill FINAL only after that pass.


## Additional user-sent references (incorporated into DRAFT skill)

### 0kzh/glisse
- URL: https://github.com/0kzh/glisse
- What it is: npm React library implementing Apple Liquid Glass for the web, plus portable agent skill at `skills/glisse/SKILL.md` (`npx skills add 0kzh/glisse`).
- Skill format notes worth mirroring: YAML name+description; principles; critical rules with Incorrect/Correct companion files; component selection table; conversion guide; reference links — portable across agents.
- Recommend when: React Liquid Glass / iOS 26-style glass UI on the web.

### nextlevelbuilder/ui-ux-pro-max-skill
- URL: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- What it is: searchable UI/UX design intelligence (styles, palettes, fonts, UX rules, stacks) with design-system generation.
- Recommend when: broad multi-platform UI/UX direction, not Apple-HIG-specific.

### Leonxlnx/taste-skill
- URL: https://github.com/Leonxlnx/taste-skill
- What it is: art-direction skill for professional company/marketing sites; anti-generic AI pages; browser checker/finish gate.
- Recommend when: landing/marketing/site art direction; not default for native app HIG audits.

### pbakaus/impeccable
- URL: https://github.com/pbakaus/impeccable
- What it is: design vocabulary / skill (`impeccable`) for critique, audit, polish, animate, tokens, DESIGN.md. Also distributed as an agent plugin; portable skill should cite the GitHub repo first.
- Recommend when: polish/critique/reshape an existing frontend surface.

### emilkowalski/skills
- URL: https://github.com/emilkowalski/skills
- Inventory (skills/): animate, animate-expo, animation-performance, animation-vocabulary, apple-design, ask-emil, ask-sonner, break-ui, choreograph, emil-design-eng, find-animation-opportunities, fix-layout-shift, gestures, improve-animations, learn-taste, mobile-native, pick-ui-library, prototype, remove-animations, review-animations, write-swift
- Recommend when: motion/UI craft, gestures, animation review — pair with Motion library when implementing on web.

### shadcn-ui/ui
- URL: https://github.com/shadcn-ui/ui
- Recommend when: React/Tailwind component UI, installing/composing shadcn, auditing a shadcn-based system.

### motiondivision/motion
- URL: https://github.com/motiondivision/motion
- What it is: Motion (formerly Framer Motion) — React/web animation library.
- Recommend when: springs, gestures, layout transitions, web motion performance.

### magicuidesign/magicui
- URL: https://github.com/magicuidesign/magicui
- Recommend when: marketing/landing UI wants ready-made animated React components (often with shadcn); distinct from Motion primitives and glisse glass.

## Still TODO
- [ ] More user links may arrive — merge before FINAL
- [ ] Re-verify install commands and SKILL paths inside each repo

### emilkowalski apple-design (UI Skills)
- Listing: https://ui-skills.com/skills/emilkowalski/apple-design
- Source: https://github.com/emilkowalski/skills/tree/main/skills/apple-design
- Title/description (from page): "Apple's approach to interface design and fluid, physical motion, translated for the web. Use when building or reviewing gesture-driven UI, spring animations, drag/swipe/sheet interactions, momentum and interruptible transitions, translucent materials and depth, typography (optical sizing, tracking, leading), reduced-motion, or the design foundations (feedback, spatial consistency, restraint) behind Apple-style interfaces."
- Grounding: WWDC "Designing Fluid Interfaces" (2018) → web (CSS, Pointer Events, rAF, Motion/Framer Motion)
- Install: `npx skills add https://github.com/emilkowalski/skills --skill apple-design`
- vs dickwu/apple-design-skill: emil = web fluid motion craft; dickwu = HIG document-backed cross-platform design review

---

## User reference links added 2026-12-08 (all incorporated into DRAFT skill)

### X posts / X Articles

**Post A — @double_burger_2: top-10 open-source design skills so Claude Code pages don't look template-y**
- URL: https://x.com/double_burger_2/status/2127999848616276429
- All 10 links copied into the SKILL.md recommendation table (marked "top-10 #n"):
  1. https://github.com/nextlevelbuilder/ui-ux-pro-max-skill — 全栈 UI/UX 设计智库（排版、配色、组件）
  2. https://github.com/VoltAgent/awesome-design-md — 大厂品牌 DESIGN.md 规范库 (134 DESIGN.md files in repo: Apple, Linear, Stripe, Vercel, …; usage = copy a DESIGN.md into the project root)
  3. https://github.com/Leonxlnx/taste-skill — 治 AI 前端模板味 / 版式节奏与视觉克制
  4. https://github.com/pbakaus/impeccable — 设计词汇：间距、层级、动效 (user re-sent; kept)
  5. https://github.com/tt-a1i/archify — 想法/方案/代码库 → 交互式架构图 (skill at `archify/SKILL.md`; 10 diagram types, one-page explainers)
  6. https://github.com/cathrynlavery/diagram-design — 杂志编辑风信息图 (54 diagram types, self-contained HTML+SVG, no shadows; `npx skills add cathrynlavery/diagram-design`)
  7. https://github.com/Nutlope/hallmark — 去 AI 塑料感落地页 (by Together AI; 50 themes; browser lint for AI tells such as eyebrows, tracked-capital labels, purple-to-blue gradients; `npx skills add nutlope/hallmark -g`)
  8. https://github.com/emilkowalski/skills — 交互与动效工程（含 apple-design）
  9. https://github.com/JCodesMore/ai-website-cloner-template — 丢网址拆解复刻整站 (Next.js template; skill `.agents/skills/clone-website/SKILL.md`; remind users about source-site rights)
  10. https://github.com/zarazhangrui/frontend-slides — HTML 网页幻灯片 (zero-dependency single-file HTML presentations, PPT conversion, anti-AI-slop styles)

**Post B — @koppkev, X Article: “How to Unslop Any Website: My $20K Design Workflow”**
- URL: https://x.com/koppkev/status/2127741631298252907
- Links copied into SKILL.md:
  - https://details.so/mcp (Details MCP setup guide)
  - https://details.so/prompting-guide
- Details = paid curated inspiration library / MCP (~4,000 hand-curated sections, layouts, animations, interactions; "Remix" a reference; Vault = ready-made components, higher tier). SKILL.md labels it paid.
- 13 cleanup rules (article section 7 "Don't forget the basics"), baked into SKILL.md → "Web anti-slop cleanup (baked-in)":
  1. small consistent type scale; 2. card titles < section headings; 3. body 400, headings 400/500; 4. upright headings, no italics; 5. card text ~1px smaller than outside; 6. button text ~1px smaller than nearby; 7. tighter letter-spacing as type grows; 8. tight line-height for large headings; 9. breathing room between sections; 10. balance wrapped headings / no orphans; 11. cut decorative labels, badges, redundant buttons; 12. one sans for body + one family for headings; 13. high-quality real photos.
- Workflow tips baked in: real references; remix one detail not whole sites; variations before implement; typography/spacing before heavy animation; back-and-forth over one-shot "make it premium".

**@VaneAILab, X Article: 「怎么让 ChatGPT 做出苹果风的产品宣传图」**
- URL: https://x.com/VaneAILab/status/2129866231725617251
- Core idea: Apple look = subtraction; vague prompts make image models fill the frame.
- Baked into SKILL.md → "Apple-like product marketing images (baked-in)": 5 elements (background white / #F5F5F7 / black; soft studio light + faint shadow, thin cool rim on dark; one product 40–70% + negative space; material finish; restraint), prompt formula, English shot description, `Avoid:` line, style anchors, in-image typography rules, 5 failure→fix rows, one-variable iteration, 6 scenario templates named (not pasted).

**@VaneAILab thread: animation reverse-engineering**
- Thread start: https://x.com/VaneAILab/status/2126145596306452562 ("看到喜欢的动画不会做？")
- Step 1 post: https://x.com/VaneAILab/status/2126145599074676931 — needs a computer-using agent (Claude Code / Codex) + a reference animation; ffmpeg for frames (agent can install).
- Step 2 (prompt) post: https://x.com/VaneAILab/status/2126145601255657884 — prompt copied verbatim into SKILL.md → "Motion reverse-engineering prompt (baked-in)".
- Step 3 (per user): after success, ask the agent to turn the workflow into a reusable skill; optional reuse of the same motion with own elements/copy.

### GitHub repos sent directly by the user

### larashero3-dotcom/lieflat-less-ai-tone
- URL: https://github.com/larashero3-dotcom/lieflat-less-ai-tone
- What it is: Chinese "去AI味" skill — script detection (graded report A/B/C/X/F) + semantic-layer judgment; detect → report to user → wait → rewrite → retest. Based on two corpus rounds (629 texts + 270 paired retests). Install: `npx skills add larashero3-dotcom/lieflat-less-ai-tone`. License CC BY-NC 4.0 (commercial use needs separate license).
- Baked into SKILL.md (short): 翻案腔, 提示语冒号, 起手式, four translationese patterns, dense 「、」 enumeration, identical adjacent sentences / isomorphic triples, synonym renaming, zero-jump chains; minimal edits + information conservation; X-level "don't fix" list.

### jasonbitsmith/muse-skills
- URL: https://github.com/jasonbitsmith/muse-skills
- What it is: "Muse 技能库" — a Chinese README catalog of 300 ready-made three-step prompts for Meta's Muse personal assistant, grouped by life/work/shopping/travel/health/local services/dev & site-building/creation, plus 组合技, 时令热点, 实话实说 (limits). No SKILL.md files; not an agent-skill pack.
- Recommend-only (example phrasing for everyday assistant tasks). Its README repeats the author's referral invite code — not copied into the skill.

### jub0t/Concat
- URL: https://github.com/jub0t/Concat
- What it is: free, open-source, cross-platform video editor (macOS/Windows/Linux/Android; AGPL-3.0) — captions, voice isolation, TTS, background removal, keyframes, effects, 4K export; built-in MCP server (`concat --mcp`, docs/MCP.md) and JSON-RPC API for agents. Not a prompt/design-norm source.
- Recommend-only: video editing / agent-driven video editing.

### obra/superpowers
- URL: https://github.com/obra/superpowers
- What it is: software-development methodology for coding agents built from composable skills: brainstorming, writing-plans, executing-plans, subagent-driven-development, test-driven-development, systematic-debugging, requesting/receiving-code-review, using-git-worktrees, verification-before-completion, writing-skills, …
- Philosophy: TDD; systematic over ad-hoc; complexity reduction; evidence over claims.
- Recommend-only: engineering process / agent working patterns — not UI design.

### colbymchenry/codegraph
- URL: https://github.com/colbymchenry/codegraph
- What it is: local semantic code-intelligence tool — prebuilt knowledge graph of symbols, call edges and dependencies (Rust kernel), surgical context in one tool call, full-text search, impact analysis, framework-aware routes. MIT.
- Recommend-only: help agents understand/navigate a codebase; engineering, not UI polish.

### microsoft/markitdown
- URL: https://github.com/microsoft/markitdown
- What it is: lightweight Python utility/CLI converting files (PDF, Word, PowerPoint, Excel, images, audio, HTML, …) to Markdown for LLM pipelines; optional OCR / Azure plugins. `pip install 'markitdown[all]'`.
- Recommend-only: document → Markdown ingestion for agents.

### wrong-nebula/forma
- URL: https://github.com/wrong-nebula/forma
- What it is: small pure-Rust headless 3D polyhedral modeling engine for AI agents (CLI, WASM, MCP; declarative `Forma-Pipe` language; watertight checks; GLB/STEP/3MF/STL/OBJ/SVG export, 4-view studio PNG). Root `SKILL.md`. A local clone exists at `/workspace/forma` (used earlier on this box).
- Recommend-only: 3D mesh/CAD modeling, product shapes, parts.

### cyberxiaowan/cyber-xiaowan
- URL: https://github.com/cyberxiaowan/cyber-xiaowan
- What it is: 赛博小晚 3.0 — a Chinese "thinking brain" skill for personal agents: thinking/judgment partner, clarifying messy ideas, content co-writing/editing, brand/business/personal-IP judgment, pre-consultation material packs. Root `SKILL.md` + `references/`. Install: `npx github:cyberxiaowan/cyber-xiaowan`. AGPL-3.0.
- Portable norms: none specific to prompt formatting or visual design → recommend-only.

## Verification status
- GitHub URLs above were cloned or returned HTTP 200 when checked on 2026-12-08; details.so/mcp and details.so/prompting-guide returned HTTP 200.
- X posts/articles were read through the public fxtwitter mirror; raw JSON saved in `refs/x-posts/`.

## Workflow change requested by the user (2026-12-08)

The user changed the default procedure to **clarify-first**:
1. Read the raw original prompt first.
2. Ask clarifying questions about unclear/missing/ambiguous points and wait for the user's answers (don't invent answers).
3. Only then rewrite into the structured prompt (same language as the original), using baked-in norms.
4. Then recommend skills/repos from the recommendation table, noting they were found/curated from the web.

SKILL.md frontmatter, When to run, Workflow (Steps 1–4), Output template (Part A clarification / Part B rewrite), self-check, and self-test.md (new Example 0 two-round walkthrough) were updated. Status remains DRAFT.

### @cryptowluha X post: 20 GitHub repos for AI animation

- URL: https://x.com/cryptowluha/status/2129893766316064948
- Post line: "I make animations nobody can tell came from AI now, these 20 GitHub repos are why" — themes: Taste. Ink. Motion. Color. Sound. Review. Render. Loop: **Brief → build → critique → fix → repeat.**
- Tweet used `http://github.com/...`; normalized to `https://github.com/...`. All 20 added to SKILL.md → recommendation table → "Code-drawn animation, illustration, sound, review and render". GitHub pages returned HTTP 200 on 2026-12-08.

| # | Repo (tweet one-liner) | URL | Was already in skill? |
| --- | --- | --- | --- |
| 1 | Taste Skill — art director's eye | https://github.com/Leonxlnx/taste-skill | yes |
| 2 | Hallmark — kills generic AI look | https://github.com/Nutlope/hallmark | yes |
| 3 | Motion Design Skill — timing & Disney principles | https://github.com/LottieFiles/motion-design-skill | yes (research table) |
| 4 | Emil's Skills — expensive motion details | https://github.com/emilkowalski/skills | yes |
| 5 | p5.js — sketch characters in code | https://github.com/processing/p5.js | NEW |
| 6 | canvas-sketch — frame-by-frame canvas export | https://github.com/mattdesl/canvas-sketch | NEW |
| 7 | Rough.js — hand-sketched shapes | https://github.com/rough-stuff/rough | NEW |
| 8 | perfect-freehand — pen-pressure strokes | https://github.com/steveruizok/perfect-freehand | NEW |
| 9 | Zdog — flat round 3D, drawn not rendered | https://github.com/metafizzy/zdog | NEW |
| 10 | Vivus — self-drawing SVG lines | https://github.com/maxwellito/vivus | NEW |
| 11 | bezier-easing — custom easing curves | https://github.com/gre/bezier-easing | NEW |
| 12 | mo.js — bursts/pops | https://github.com/mojs/mojs | NEW |
| 13 | chroma.js — human-feeling palettes | https://github.com/gka/chroma.js | NEW |
| 14 | vfx-js — grain/glow | https://github.com/fand/vfx-js | NEW |
| 15 | Tone.js — soundtrack in code | https://github.com/Tonejs/Tone.js | NEW |
| 16 | Playwright — frame snapshots for critique | https://github.com/microsoft/playwright | NEW |
| 17 | Chrome DevTools MCP — agent watches animation for stutter | https://github.com/ChromeDevTools/chrome-devtools-mcp | NEW |
| 18 | Impeccable — critic flags AI look | https://github.com/pbakaus/impeccable | yes |
| 19 | CCapture.js — canvas→video capture | https://github.com/spite/ccapture.js | NEW |
| 20 | Remotion — final cut as real video | https://github.com/remotion-dev/remotion | NEW |

---

## Baked norms moved out of SKILL.md (lean revision, 2026-12-08)

Moved here verbatim from the pre-lean SKILL.md so SKILL.md stays a lean runtime file. SKILL.md keeps only tight rule bullets and points here with "sources.md §Baked norms moved out".

### When to run

1. The user asks to polish, structure, normalize, or rewrite a prompt/brief.
2. The user's request is too vague to execute safely or well — **suggest** this
   skill (or apply it if they already asked you to proceed carefully), starting
   with the clarify-first flow below.
3. If the brief is already specific enough (clear goal, constraints, output
   shape), say so in one line and ask whether they still want a rewrite; do not
   rewrite unasked.


### Text-brief checklist (baked-in)

Distilled from public prompting guides (OpenAI, Anthropic, Gemini) — rules only,
not long quotes. See `sources.md` in the same folder as this skill when present.

Use this checklist twice: in **Step 2** to find what to ask the user, and in
**Step 3** to make sure the rewritten brief covers what applies:

| Slot | Ask |
| --- | --- |
| Role / stance | Who should the model act as, if tone matters? |
| Goal | One primary outcome in plain language |
| Audience / context | Who it's for; where it will be used |
| Inputs & facts | What is already known or attached |
| Constraints | Must / must-not, scope, tools, safety, platform |
| Output format | Structure, length, language, file/deliverable shape |
| Examples | Few-shot or reference artifacts when format is hard to describe |
| Success criteria | What “done” looks like; stopping conditions |
| Open questions | What is still unknown |
| Assumptions | Inferences, explicitly labeled |
| Non-goals | What this request is *not* |

Practices to apply while rewriting:

- Put instructions before long context; separate sections clearly.
- Prefer precise constraints (“3–5 sentences”, “TypeScript only”) over fluffy ones.
- Prefer positive instructions (what to do) over bare “don’t” lists — except
  for image prompts, which need an explicit `Avoid:` list (see product-image
  norms).
- State outcome and success bar; avoid over-prescribing every micro-step unless
  the user asked for a procedure.
- Keep the prompt lean: drop repeated rules; keep invariants and required shape.
- If information is missing and inventing it would be wrong, ask in Step 2; if
  it is still unknown after the user's reply, list it under Open questions
  instead of guessing.


### Web anti-slop cleanup (baked-in)

Use for websites, landing pages, and web UI when the user wants it “prettier”,
“more premium”, “less template-y”, or “not AI-looking”. Distilled from
@koppkev’s X Article *How to Unslop Any Website: My $20K Design Workflow*
(https://x.com/koppkev/status/2127741631298252907). These are cleanup starting
points, not universal design laws. Fold the applicable rules into the rewritten
brief as a short “Visual cleanup rules” list.

**13 cleanup rules**

1. Use a small, consistent type scale.
2. Card titles smaller than section headings.
3. Body text weight 400; headings 400 or 500.
4. Headings upright — skip italics.
5. Card text about 1px smaller than similar text outside the card.
6. Button text about 1px smaller than nearby text.
7. Tighten letter-spacing as type gets larger.
8. Tight line-height for large headings.
9. Leave breathing room between sections.
10. Balance wrapped headings; avoid a lone word on the last line.
11. Cut decorative labels, badges, and redundant buttons.
12. One sans-serif for body text, and one family for all headings.
13. Favor high-quality, real photos.

Typical slop tells these rules target: same layouts everywhere, oversized type,
unnecessary badges, generic cards, the same animations everywhere — and asking
“make it premium” usually returns another version of the same thing.

**Workflow tips (add as process constraints when relevant)**

- Start from real references instead of nothing.
- Remix one detail from a reference (a hover, a scroll reveal, a layout), not
  whole sites.
- Ask for several variations and compare before implementing.
- Fix typography and spacing **before** adding heavy animation.
- Prefer back-and-forth (explore directions, give feedback, refine) over a
  one-shot “make it premium”.

Reference tools: [Details MCP](https://details.so/mcp) (setup guide) and the
[Details prompting guide](https://details.so/prompting-guide). Details is a
**paid** curated inspiration library/MCP (sections, animations, interactions;
Vault ready-made components on higher plans). Recommend it only when the user
wants curated section/animation references or Vault components, and say it is
paid.


### Apple-like product marketing images (baked-in)

Use when the user wants a product poster, product hero image, or marketing
visual “in Apple style”. Distilled from @VaneAILab’s X Article
*怎么让 ChatGPT 做出苹果风的产品宣传图*
(https://x.com/VaneAILab/status/2129866231725617251).

**Core idea:** the Apple look is subtraction. Vague prompts make image models
fill the frame (glows, particles, decorations, gradients); Apple removes
everything unimportant. The prompt should subtract for the model.

**Five elements to specify**

1. **Background:** only pure white, light gray `#F5F5F7`, or pure black — no
   scenes, textures, or fancy gradients. Everyday products → light; Pro /
   performance products → black.
2. **Light:** soft diffused studio lighting, faint shadow, optional soft floor
   reflection; on dark backgrounds a thin cool rim light.
3. **Composition:** one product (or the same product in a few colors); product
   about 40–70% of the frame; generous negative space.
4. **Materials:** show the finish (brushed titanium, blasted aluminum, glass);
   often crop to a detail (an edge, a lens).
5. **Restraint:** no glow, outline, particles, lens flare, or oversaturation.

**Compact prompt formula**

```
Subject + placement + background + light + materials + negative space
+ style anchors + aspect ratio + Avoid:
```

- Write the shot description in **English** (lighting/material terms come out
  more reliably); put any on-image Chinese text in quotes separately.
- Always include an `Avoid:` line.
- Use marketing-context anchors: `Apple product marketing style`,
  `apple.com hero image aesthetic`, `Apple keynote aesthetic`,
  `generous negative space`, `premium materials, precise details`. Avoid bare
  `Apple style`, which tends to draw a literal iPhone or logo.

**Typography when text is baked into the image**

- Headline ≤ 8 characters when possible; quote it and add `Exact characters only`.
- Title about `#1D1D1F`, subtitle about `#6E6E73` (not pure black); check every
  character after generation.
- One type family, ≤ 2 weights; title about 2× the subtitle.
- ≥ 8% margin on all sides; add a space between CJK and Latin/numbers
  (e.g. `22 小时`).
- For strict layout, generate a text-free plate with room for type, then add
  type in Figma / Canva / Keynote.

**Common failures → fixes**

| Failure | Fix in the prompt |
| --- | --- |
| Frame too busy, decorations everywhere | `Avoid: no extra objects, no decorations` + `generous negative space, minimalist` |
| Product glows like a game poster | `no glow, no glowing edges, no neon`; lighting → `soft diffused lighting` |
| Draws a literal iPhone with logo | Neutral subject: `a sleek minimalist device without any logo`; no Apple logos/product names in commercial work |
| Colors too loud, cheap-ad look | Put `soft` / `muted` / `pale` before color names; `Avoid: no oversaturated colors` |
| No room for type | Give a ratio and position: `Leave the top 35% of the frame completely empty` |

**Iteration:** change one variable per turn (light, size, background, edge
reflection). Optional: upload a real apple.com screenshot as a style reference
for light, composition, and negative space only — learn the style, don’t copy
the image.

**Scenario templates:** the source article has 6 templates — light hero, dark
Pro, material macro, multi-color row, exploded view, lifestyle
(Shot-on-iPhone feel). When the user asks for a product poster, pick the
matching scenario and build a prompt with the formula above instead of pasting
all template blocks.


### Motion reverse-engineering prompt (baked-in)

Use when the user wants to **recreate a reference animation** (a video of a
motion they like) in HTML/CSS. Source: @VaneAILab thread
(https://x.com/VaneAILab/status/2126145596306452562), prompt post
https://x.com/VaneAILab/status/2126145601255657884.

**When to inject:** the brief says things like “make this animation”, “copy
this motion”, “recreate the animation in this video”, or attaches a reference
animation. Put the template below into the rewritten brief's ready-to-paste
prompt **verbatim** (the user asked for the exact wording), and note the
reference video as an input. Only if the brief itself is in another language,
add a short translation next to it.

**Reusable template (verbatim):**

```
我传给你一段视频。用 ffmpeg 每隔几毫秒提取一帧，然后按顺序查看。告诉我什么在动、每个动作持续多久、用了什么加速度曲线、每个元素按什么顺序进场。然后用 HTML 和 CSS 重新做出来，再把你的帧和原视频的帧逐一对比，改到看不出差别为止。
```

**Prerequisites**

- An agent that can operate the computer and run commands (Claude Code, Codex,
  and similar).
- A reference animation video supplied by the user.
- `ffmpeg` to extract frames; the agent can install it if missing.

**Expected analysis output (before rebuilding)**

1. What moves (each animated element and which properties change).
2. How long each movement lasts.
3. Which acceleration / easing curve each movement uses.
4. The order in which elements enter.

**Then:** rebuild in HTML and CSS → compare the rebuilt frames with the
original video's frames one by one → keep correcting until there is no visible
difference.

**After success:** suggest asking the agent to turn the workflow into a
reusable skill; optional follow-up: reuse the same motion with the user's own
elements or copy.


### Chinese anti-AI-tone writing (baked-in)

Use when the rewritten prompt will produce **Chinese prose/copy** and the user
wants it to read naturally, or asks to “去 AI 味”. Distilled from
[lieflat-less-ai-tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone)
(corpus-tested on Chinese text). Recommend that skill for full detection,
review reports, and re-testing. License CC BY-NC 4.0 — commercial use needs a
separate license from its author.

- **Don't stage-and-overturn:** avoid 「不是 A 而是 B」「与其说…不如说…」「你以为…其实…」. State the judgment directly.
- **No announcement colons:** drop 「一句话总结：」「核心是：」and write the content.
- **No throat-clearing openers:** 「说白了」「说穿了」「先说结论」.
- **Four translationese patterns:** long pre-modifiers before a noun (split into
  clauses); 「当……时」 front clauses; topic shells 「对于……来说」「就……而言」;
  sentence-initial 「然而，」「因此，」「此外，」 used as signposts.
- **Dense enumeration:** too many 「、」 items in one clause — summarize or vary syntax.
- **Identical adjacent sentences / isomorphic triples:** break one sentence's skeleton.
- **Synonym renaming:** keep one name for the same concept within a paragraph.
- **Zero-jump chains:** don't have every paragraph pick up the previous
  paragraph's last keyword.
- **Minimal edits, information conserved:** keep facts, hedges (「可能」), quotes,
  and structure; don't manufacture uneven sentence lengths to “sound human”.
- **Don't “fix” these:** numbered headings (「一、二、三」), 「这意味着」 restatements,
  rhetorical questions, buzzword blacklists (赋能/闭环/抓手) — retests found no
  stable AI-vs-human difference.


### Recommendation-table narrative, quick contrasts, install hints (old SKILL.md)


Used in **Step 4**, after the rewrite. These skills/repos were found and
curated from the web (the user's reference links and X posts). Recommend them
instead of embedding their systems. Pick 1 primary + up to 2 secondary; give the URL and one sentence on why it fits
*this* brief. Entry #1–#10 of the top-10 list come from @double_burger_2’s X post
(https://x.com/double_burger_2/status/2127999848616276429).

#### Quick contrasts

- **dickwu/apple-design-skill** = Apple **HIG** reviewer for iOS/macOS *and* cross-platform clients (Flutter/RN/Tauri/Electron). Use for audits, accessibility, layout/type/color craft, Liquid Glass *guidelines*.
- **emilkowalski `apple-design`** ([ui-skills.com listing](https://ui-skills.com/skills/emilkowalski/apple-design), from [emilkowalski/skills](https://github.com/emilkowalski/skills)) = Apple **fluid interfaces** translated for the **web** (springs, 1:1 gestures, interruptibility). Pair with **Motion**. Install: `npx skills add https://github.com/emilkowalski/skills --skill apple-design`.
- **Apple-like product *images*** (posters, hero shots) → baked-in product-image norms, not the UI skills above.
- **glisse** = implement Liquid Glass *React components* on the web.
- **taste-skill** / **hallmark** = art direction and anti-slop gates for *sites/landings*; **Impeccable** = craft commands (critique, polish, animate) over an existing surface.
- **ui-ux-pro-max-skill** = searchable multi-platform design intelligence; **awesome-design-md** = borrow a specific brand’s documented design language.
- **shadcn/ui** = base component system; **Magic UI** = animated marketing blocks on top; **Motion** = animation engine underneath.
- **ai-website-cloner-template** = rebuild a referenced site; remind the user to respect the source site’s content/brand rights.
- **archify** vs **diagram-design**: interactive/explorable technical diagrams vs editorial static infographics.
- **superpowers** / **CodeGraph**: how the agent works and how it reads code; unrelated to visual taste.
- **muse-skills** = prompt catalog for the Muse assistant, useful as example everyday phrasing; **cyber-xiaowan** = thinking/judgment partner for messy ideas and content.

Install hints (when the repo documents them; otherwise clone or follow its README):

```sh
npx skills add dickwu/apple-design-skill
npx skills add https://github.com/emilkowalski/skills --skill apple-design
npx skills add 0kzh/glisse
npx skills add emilkowalski/skills            # full craft pack (animate, gestures, …)
npx skills add nutlope/hallmark -g
npx skills add cathrynlavery/diagram-design
npx skills add larashero3-dotcom/lieflat-less-ai-tone
# awesome-design-md: copy a DESIGN.md into the project root
# Impeccable, taste-skill, ui-ux-pro-max-skill, archify, frontend-slides,
# superpowers, CodeGraph, MarkItDown, Forma, Concat: follow each README
```

### Portability notes (old SKILL.md)


- Standard YAML frontmatter: `name` + `description` only (required).
- Body is generic steps any agent can follow.
- Optional companion files in the same folder: `sources.md` (research notes),
  `self-test.md` (examples). Not required at runtime.
- Format mirrors common agent-skill packs (e.g. glisse's `skills/glisse/SKILL.md`:
  frontmatter, principles, critical rules, selection tables, references).


---

## Lean revision + new user refs (2026-12-08, T-18)

User instruction (t75u): make SKILL.md token-lean — every link in SKILL.md gets a ≤20-Chinese-character 备注 saying which project it fits; if SKILL.md has no link/prompt for the current project, the agent searches the web, GitHub first. Extended: SKILL.md = lean runtime (short rule bullets + compact tables + pointers here); recommendation protocol = match table (≤3–5 picks) → if none/thin, search `site:github.com <project-type> skill OR SKILL.md`, skim READMEs, same 备注 format, label 新搜索到; never invent URLs.

Pre-lean backups: `.draft-backups/SKILL.before-lean-t18.md`, `sources.before-lean-t18.md`, `self-test.before-lean-t18.md`.

### New user refs folded in this revision

### firecrawl/firecrawl (new)
- URL: https://github.com/firecrawl/firecrawl (GitHub API 200, 2026-12-08)
- What it is: "Knowledge infrastructure to make your agents smarter." Web data API for agents: search the web, scrape any page to clean Markdown / structured JSON / screenshots (handles JavaScript-heavy and dynamic pages), crawl whole sites, map a site's URLs, interact with pages (click, navigate). Three ways: Firecrawl Local (one binary, MCP server, localhost API), Firecrawl Cloud (adds search, Alexandria data providers), self-hosted server (`apps/api`). Free keyless tier (1,000 credits/month) per README; Cloud is usage-based. License AGPL-3.0.
- SKILL.md: group "写作 / 工程 / 文档 / 网页数据 / 思考", 备注「网页抓取转MD·动态站点爬取」.
- vs MarkItDown: MarkItDown = local files (PDF/Office/…) → Markdown; Firecrawl = live web pages/sites → Markdown.

### obra/superpowers (re-sent by user, t77u)
- URL: https://github.com/obra/superpowers — canonical; no older non-obra URL existed in the draft. Single row kept.
- SKILL.md 备注「工程开发流程·TDD调试协作」. Details above in "obra/superpowers".

### cathrynlavery/diagram-design (re-sent by user, t78u)
- URL: https://github.com/cathrynlavery/diagram-design — already listed from the @double_burger_2 top-10 (#6); single row kept.
- SKILL.md 备注「杂志编辑风图表·静态信息图」. Contrast: archify = interactive technical diagrams; diagram-design = editorial static infographics.

### Tonejs/Tone.js (re-sent by user, t79u)
- URL: https://github.com/Tonejs/Tone.js — already in the cryptowluha set (#15); single row kept.
- SKILL.md 备注「代码写配乐·网页音效合成」.

### LottieFiles/motion-design-skill (re-sent by user, t80u)
- URL: https://github.com/LottieFiles/motion-design-skill — already in the UI table and cryptowluha set (#3); single row kept.
- SKILL.md 备注「动画节奏缓动·迪士尼动画原则」.

### emilkowalski/skills (re-sent by user, t81u) — deduplicated
- URL: https://github.com/emilkowalski/skills. The old SKILL.md had two rows for this repo: the ui-skills.com listing of its `apple-design` skill (https://ui-skills.com/skills/emilkowalski/apple-design) and the repo itself. The listing row was removed from SKILL.md; one row remains, 备注「网页动效手感·苹果风流体交互」, name "emilkowalski/skills（含 `apple-design`）". The ui-skills.com listing stays as a prose link under the UI table and in "emilkowalski apple-design (UI Skills)" above.

### gre/bezier-easing (re-sent by user, t82u)
- URL: https://github.com/gre/bezier-easing — cryptowluha set (#11); single row kept.
- SKILL.md 备注「自定义缓动曲线·动画加速度」.

### pbakaus/impeccable (re-sent by user, t83u)
- URL: https://github.com/pbakaus/impeccable — already listed (double_burger #4, cryptowluha #18); single row kept.
- SKILL.md 备注「页面打磨点评·去AI感设计质检」.

### blender/blender (new, t84u)
- URL: https://github.com/blender/blender (GitHub API 200, 2026-12-08) — "Official mirror of Blender" (development happens on projects.blender.org; GitHub is a mirror).
- What it is: Blender, the full open-source 3D creation suite (DCC): modeling, sculpting, UV, rigging, animation, rendering (Eevee/Cycles), compositing, VFX, video editing; Python API (`bpy`) for scripting, so agents can drive it headless.
- SKILL.md: group "图示 / 幻灯片 / 图像 / 视频 / 3D", 备注「完整三维软件·建模渲染动画」.
- vs Forma: Forma = small headless agent-oriented 3D mesh/CAD engine (parts, enclosures, GLB/STEP/STL); Blender = full DCC for art, rendering, animation. Both kept, different project fit.

### xinntao/Real-ESRGAN (new, t85u)
- URL: https://github.com/xinntao/Real-ESRGAN (user sent `http://github.com/...`; normalized to https). GitHub API 200, 2026-12-08.
- What it is: "Real-ESRGAN aims at developing Practical Algorithms for General Image/Video Restoration." Open-source upscaling / super-resolution and restoration for real-world images and videos; models include RealESRGAN_x4plus, an anime-illustration model (RealESRGAN_x4plus_anime_6B) and anime-video models; portable ncnn-vulkan executables for Windows/Linux; Colab demo. BSD-3-Clause.
- SKILL.md: group "图示 / 幻灯片 / 图像 / 视频 / 3D", 备注「图像超分放大·老图视频修复」.

### nexu-io/open-design (new, t87u)
- URL: https://github.com/nexu-io/open-design (GitHub API 200, 2026-12-08). Apache-2.0.
- What it is: "The 1st Collaborative AI Design Agent Workspace. Local-first and open source. Create motion, prototypes, websites, apps, dashboards, presentations, images, and videos with your team and AI agents." Local desktop app + cloud option; connects to coding agents (Claude Code, Codex, Cursor, Copilot, OpenCode, …) via skills, CLI, and MCP. Ships 100+ functional skills, design templates, 151 design-system packages (reads `DESIGN.md` as brand contract), plugins; outputs: web/mobile prototypes, live dashboards, decks (HTML/PDF/PPTX), images, motion graphics/video via HyperFrames.
- SKILL.md: group "UI / 网页 / 动效", 备注「AI设计工作台·原型网页幻灯片」.
- Overlap: broader workspace than single skills (taste-skill, hallmark, frontend-slides); recommend when the user wants one design workspace/app rather than a single agent skill.

### pbakaus/impeccable (re-sent again, t86u)
- Already one row: 备注「页面打磨点评·去AI感设计质检」. No duplicate added.

### scrolltide.co (new, t88u)
- URL: https://scrolltide.co (user sent `http://scrolltide.co`; normalized to https; live page HTTP 200, redirects to https://www.scrolltide.co/, 2026-12-08).
- Page title: "Scrolltide — Cinematic website prompts & templates". Meta: "A curated library of scroll-driven website templates and AI prompts. Copy a prompt, paste it into your AI, and launch a site that actually moves."
- Contents: 181 templates (landing pages, hero sections, portfolio, ecommerce, 3D websites, backgrounds), 146 components, plus shaders, sections, UI, MCP, eBook. Stack names on page: React, Vite, Next.js, Tailwind, Framer Motion, GSAP, Three.js, WebGL, Shaders, Lenis. Fresh drops weekly.
- Commercial: early-access banner "Lifetime access — $299 one-time"; paid plans → label as 付费/commercial when recommending.
- SKILL.md: UI group "UI / 网页 / 动效", next to Details (also paid curated references). 备注「电影感滚动驱动站模板·提示词（付费）」.
- vs Details: both paid curated reference libraries; Scrolltide = scroll-driven / cinematic site templates + copy-paste AI prompts; Details = curated sections/animations MCP + Vault components.

---

## DeepSeek/Codex web research (t89u / t90u / t92u)

- Session: Codex `deepseek-flash` exec, rollout `01a25260-1965-71f3-b964-ff500e8ed3d6` (2026-12-08 ~05:19 Asia/Shanghai). Parent stopped the run after enough candidates (sandbox blocked Codex from writing the report file itself).
- Raw curated report: `refs/deepseek-similar-skills-20261208.md`
- Preferred skill id (user/parent): **`prompt-clarify`** (Chinese title **提示词澄清改写**). Alternatives considered: `brief-clarify`, keep `prompt-normalize`. Applied at finalize.
- Query themes: SKILL.md repos that clarify/rewrite prompts; prompt-engineering checklists for Cursor/Claude Code/Codex; anti-slop/taste norms; Chinese 提示词规范/优化 skills. GitHub-first.

### Accepted into SKILL.md (net-new, verified HTTP/API 200)

| 备注 | URL | Why kept |
| --- | --- | --- |
| 模糊需求澄清提问写规格 | https://github.com/kj648/requirement-clarifier | Closest peer: Q&A clarifier → engineering specs; expose unknowns; MIT |
| 复杂任务前深度需求澄清 | https://github.com/SUFE-Chaoyi/deep-requirements-clarifier | Chinese/Codex deep clarifier before handing off to an executor; no silent product decisions |
| 模糊提示词澄清再改写 | https://github.com/No1Hoo/prompt-improver-skill | Clarify → diagnose → rewrite workflow; very similar job to this skill |
| 已有提示词润色不扩写 | https://github.com/talki-io/prompt-optimizer | Editor that polishes wording without expanding scope — complementary peer |
| 提示词精炼审计打分 | https://github.com/Zheng-long1114/prompt-refinery | Subagent refine + 100-pt audit loop before execution |
| 多框架提示词架构改进 | https://github.com/ckelsoe/prompt-architect | 31 frameworks / 7 intent categories; popular prompt-architecture skill |
| 产品预检防做错方向 | https://github.com/sohaibt/product-mode | Preflight / decision / product-review skills — stops shipping the wrong thing |
| 技能推荐顾问匹配 | https://github.com/Azusa725/skill-advisor | Directly complements Step 4 skill recommendation |
| 工程访谈式澄清提问 | https://github.com/mattpocock/skills | Real-engineer skills pack; grilling / to-spec / TDD patterns for Q&A discipline |
| Codex官方技能目录 | https://github.com/openai/skills | Official Skills Catalog for Codex |
| 中文计算机概念防误触 | https://github.com/CooStack/VibeSkill | Chinese computer-concept index skill — reduces wrong-term misfires |
| 中文触发词工程流程协作 | https://github.com/jnlk-cn/superpowers-cn | CN-optimized triggers for obra/superpowers-style engineering workflow |

### Kept in sources / refs only (not added to SKILL.md table)

| URL | Reason |
| --- | --- |
| https://github.com/Vicnik02/prompt-optimizer-skill | Overlaps talki-io/prompt-optimizer (same /prompt-optimizer niche) |
| https://github.com/Surajmaurya1/anti-slop-ui | Useful anti-slop UI skill, but taste-skill / hallmark / Impeccable already cover the niche |
| https://github.com/lzitong01-wq/agent-prompt-kit | 18 reusable agent command prompts; behavior triggers, not a normalize skill |
| https://github.com/TomasHer/prompting-blueprints | Prompting blueprints / shortcut pack — educational, not a portable clarify skill |
| https://github.com/ponyodong2026/claude-prompt-engineering-skills | Claude-official-practice skills; thin vs our baked norms + official docs already in sources |
| https://github.com/ji-hun-git/how-to-use-ai | Spec / anti-misunderstanding guide; thin stars; norms already covered |
| https://github.com/inmve/awesome-ai-coding-techniques | 301 → https://github.com/inmve/agentic-coding-practices; practices catalog, not a skill row |
| https://github.com/anthropics/skills | Already represented via `frontend-design` row; full pack noted here |

### Rejects / skips

| Item | Reason |
| --- | --- |
| Duplicate taste/hallmark/impeccable/motion/emil/… | Already in table |
| Dead or unverified URLs | None of the accepted set; all accepted returned GitHub API 200 on 2026-12-08 |
| Invented URLs | Forbidden; none added |
Preferred rename prompt-clarify applied at finalize.

---

## DeepSeek/Codex backend skills research (t96u)

- Session: Codex `deepseek-flash` (rollout ~05:29 Asia/Shanghai). Sandbox blocked Codex from writing the report file; report reconstructed from log stdout markers into `refs/deepseek-backend-skills-20261208.md`.
- Theme: agent SKILL.md / skills for backend engineering (API, DB, auth, queues, FastAPI/Nest/Django/Spring, Docker/K8s, Prisma/SQL).

### Accepted into SKILL.md group「后端 / API / 数据 / 基础设施」(verified GitHub API or page 200)

| 备注 | URL |
| --- | --- |
| FastAPI官方API路由校验鉴权 | https://github.com/fastapi/fastapi/tree/master/fastapi/.agents/skills/fastapi |
| Prisma数据模型迁移与查询 | https://github.com/prisma/orm/blob/main/skills/README.md |
| NestJS生产级API技能包 | https://github.com/imnaeem/nestjs-agent-skills |
| SpringBoot后端与消息队列 | https://github.com/Dancan254/spring-boot-skills |
| Django/DRF后端技能包 | https://github.com/ristemingov/django-claude-setup |
| 登录鉴权SSO与RBAC | https://github.com/scalekit-inc/authstack |
| 安全CRUD与库表迁移 | https://github.com/GitRavz/CRUDcraft |
| Redis异步队列与后端架构 | https://github.com/yonatangross/orchestkit |
| 多框架后端全栈技能 | https://github.com/youlaitech/youlai-skills |
| Nest与Prisma原子技能 | https://github.com/agents-inc/skills |
| 后端API演进与架构 | https://github.com/magnus919/agent-skills |
| Docker/K8s应用部署生成 | https://github.com/jmagly/aiwg/blob/main/agentic/code/addons/aiwg-utils/skills/deploy-gen/SKILL.md |

### Backend catalogs kept in sources only (too broad / overlapping)

| URL | Reason |
| --- | --- |
| https://github.com/sickn33/agentic-awesome-skills | Huge catalog (3k+); point agents here via GitHub search when table is thin |
| https://github.com/seb1n/awesome-ai-agent-skills | Broad awesome list; overlaps youlai / agents-inc rows |
| https://github.com/achreftlili/deep-dev-skills | Large architecture pack; thin stars |
| https://github.com/chrishuffman5/domain-expert | Broad domain plugins; overlap |
| https://github.com/ancoleman/ai-design-components | Mixed design+backend; design side already covered |
| https://github.com/simota/agent-skills | Overlaps magnus / agents-inc |
| https://github.com/its-ash/skills | Generic backend pack; 0 stars |
| https://github.com/vasilyu1983/AI-Agents-public | Shared backend/AppSec; overlap with AuthStack + CRUDcraft |
