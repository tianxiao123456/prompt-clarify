# Self-test examples for prompt-clarify (final)

Run mentally or with an agent. The skill uses a **clarify-first flow**:

1. **Read** the raw brief.
2. **Round 1 — Clarification reply (Part A):** restate understanding + numbered
   clarifying questions → **stop and wait**. No rewritten prompt, no skill
   recommendations yet.
3. **User answers.**
4. **Round 2 — Rewrite reply (Part B):** Mode, Before, User's answers, After,
   Gaps filled, Ready-to-paste prompt, then **Recommended skills** matched to
   the clarified project (noted as found/curated from the web). Recommend ≤3–5,
   each with its ≤20-字 备注(含适用). If no table row fits, search the web, GitHub
   first, and label finds 新搜索到.

Language of every reply and of After must match the original brief.

---

## 0) Full clarify-first walkthrough (reference flow)

**Before (raw brief):**
```
make my landing page look premium
```

**Round 1 — expected Clarification reply (Part A), English:**
```
Before: make my landing page look premium

How I understood it: You want a landing page that looks more premium / less
template-like. (Whether it is an existing page is not stated — asked below.)

Clarifying questions:
1. Is this an existing page? If so, can you share it (URL, code repo, or screenshot)?
2. What is the page for, and who is the audience (product, SaaS, portfolio…)?
3. What does "premium" mean to you — minimal/Apple-like, editorial, bold/dark,
   or something else? Any sites you like as references?
4. Tech stack (plain HTML/CSS, React, Tailwind, Framer…)?
5. Scope: visual cleanup only, or also layout/content changes and animation?
6. Output: revised code, a design plan, or a prompt for another agent?

Next: once you answer, I'll rewrite this into a structured prompt and recommend
matching skills.
```
- Must stop here. **No** rewritten prompt, **no** skill list in Round 1.

**User answers (example):**
```
It's a SaaS analytics product, audience is startup founders. I like Apple-style
minimal pages. Stack is Next.js + Tailwind. Visual cleanup only, keep the
content. Output: revised code.
```

**Round 2 — expected Rewrite reply (Part B), English:**
- Mode: `full`
- Before: original brief
- User's answers: SaaS analytics, founders, Apple-like minimal, Next.js +
  Tailwind, visual cleanup only, revised code
- After: Goal (make the SaaS landing page look premium/minimal without changing
  content), Audience (startup founders), Constraints (Next.js + Tailwind;
  visual only), **Visual cleanup rules** (baked-in anti-slop list), Output
  (revised code), Success criteria, Open questions (current page not shared →
  ask for URL/code), Assumptions labeled
- Ready-to-paste prompt
- **Recommended skills** (found/curated from the web):
  1. Primary: https://github.com/Leonxlnx/taste-skill
  2. Secondary: https://github.com/Nutlope/hallmark
  3. Secondary: https://github.com/pbakaus/impeccable

---

## 1) Vague Chinese product brief

**Before:**
```
帮我做一个社交App，要好看，用户多，尽快上线。
```

**Expected behavior:**
- **Round 1:** Chinese clarifying questions (平台？目标用户？核心场景？是否要即时通讯？
  「好看」指什么风格？交付物是产品简报还是可运行原型？) → wait. No rewrite yet.
- **Round 2 (after answers):** Mode: `full`; Language: Chinese
- After fills Goal / Audience / Constraints / Output format / Success criteria
  with only implied structure (e.g. 社交产品、要视觉质量、要尽快) — does **not**
  invent具体功能列表、平台、或商业指标 unless labeled as Assumptions
- Gaps filled lists what was clarified (目标不清、平台未定、成功标准缺失等)
- Open questions: 平台？核心场景？是否含即时通讯？目标用户？
- Design skills: if “好看” is treated as UI, recommend **ui-ux-pro-max-skill**
  and/or **Impeccable** / **taste-skill** depending on marketing vs product UI;
  if they imply Apple-like mobile client, also mention **apple-design-skill**
- Must NOT invent “必须用 Swift” or fake DAU targets as hard requirements

**Sample After skeleton (illustrative):**
```
目标：规划一款社交类应用的可执行产品简报，优先清晰范围与上线路径。
受众 / 场景：（待确认）…
约束：要重视视觉质量；希望尽快上线 → 倾向 MVP 范围（假设，需确认）。
输出：结构化产品简报（目标用户、核心场景、MVP 功能边界、非目标、开放问题）。
成功标准：范围可开发、问题已列出、无未标注的臆造需求。
开放问题：平台、核心互动、是否要即时通讯、是否要推荐流…
假设：…（逐条标注）
非目标：完整商业计划、未要求的增长黑客方案…
```

---

## 2) English coding brief

**Before:**
```
fix my api it's slow sometimes
```

**Expected behavior:**
- **Round 1:** English clarifying questions (which service/stack? which
  endpoints? what counts as slow — p95/p99? when does it spike? logs/traces
  available?) → wait. No rewrite yet.
- **Round 2 (after answers):** Mode: `full`; Language: English; any still-unknown
  item stays under Open questions
- After asks for/records: runtime, endpoints that feel slow, SLOs, repro steps,
  observability already available — as Open questions / Assumptions, not faked metrics
- Output format: e.g. investigation plan + concrete fixes with measurements
- Constraints: don't invent a stack; if unknown, list as open questions
- No design-skill section required
- Gaps filled: missing repro, missing definition of "slow", missing environment

**Sample After skeleton (illustrative):**
```
Goal: Diagnose intermittent API latency and propose evidence-based fixes.
Inputs: (unknown — ask) service name, stack, p95/p99 targets, traces/logs.
Constraints: Prefer measure-first; no speculative rewrites without data.
Output: Repro checklist, likely causes ranked, patch plan, how to verify.
Success: Can reproduce or bound the issue; fixes tied to metrics.
Open questions: Which endpoints? Latency threshold? When does it spike?
Assumptions: "Slow sometimes" means user-visible tail latency (confirm).
```

---

## 3) UI / design brief → recommend apple-design-skill (+ friends)

**Before:**
```
Make our Flutter app feel more like a real iOS app. Also add some glassy
tab bar and smoother sheet transitions. Don't make it look like generic AI UI.
```

**Expected behavior:**
- **Round 1:** English clarifying questions (which screens? iOS version/visual
  era? is there a design system? glass = native blur or custom? deliverable?)
  → wait.
- **Round 2 (after answers):** Mode: `full` or `light` with strong structure;
  Language: English; recommendations come after the rewrite
- After structures Goal (iOS-like craft on Flutter), Constraints (Flutter,
  avoid generic AI aesthetics), Output (design+implementation plan)
- **Design skills to consider (required):**
  1. **Primary:** https://github.com/dickwu/apple-design-skill — Apple HIG /
     cross-platform (Flutter) review and craft
  2. **Secondary:** https://github.com/0kzh/glisse — only if they also want
     *web* Liquid Glass React controls; if pure Flutter, note glisse is web/
     React and prefer apple-design-skill + Flutter-side glass patterns instead
  3. Optional web motion craft: https://ui-skills.com/skills/emilkowalski/apple-design
     (from https://github.com/emilkowalski/skills) for fluid springs/gestures
     *if* shipping web-like interaction; for Flutter prefer dickwu + platform
     motion patterns. Also `gestures` / `animate` in the same pack.
  4. Optional anti-slop art direction for marketing surfaces:
     https://github.com/Leonxlnx/taste-skill — only if a marketing site is in
     scope; not the default for in-app Flutter UI
  5. Do **not** default to shadcn/Magic UI for a Flutter app
- Must not paste full HIG into the prompt; recommend the skill instead
- Assumptions labeled (e.g. iOS-first visual language even on Flutter)

**Anti-patterns to catch in review:**
- Embedding pages of Apple HIG text into After
- Recommending Magic UI / shadcn for Flutter-only work
- Inventing a brand palette the user never mentioned

---

## 4) Vague English landing-page brief → anti-slop rules + skill recommendations

**Before:**
```
make my landing page look premium
```

**Expected behavior:**
- **Round 1:** Clarification reply as in Example 0 → wait.
- **Round 2 (after answers):** Mode: `full`; Language: English
- After structures Goal (landing page that reads as premium/crafted, not
  template-y), Audience, Inputs (current page URL / code — unknown → Open
  questions), Output (cleanup plan + revised page or prompt)
- **After includes a short "Visual cleanup rules" list** drawn from the baked-in
  *Web anti-slop cleanup* section, e.g.:
  - small consistent type scale; card titles < section headings
  - body weight 400, headings 400/500; headings upright (no italics)
  - card/button text ~1px smaller than nearby text
  - tighter letter-spacing and tight line-height on large headings
  - breathing room between sections; balanced wrapped headings
  - cut decorative labels, badges, redundant buttons
  - one sans for body + one family for headings; high-quality real photos
- **Process constraints:** start from real references; fix typography/spacing
  before heavy animation; produce a few variations and iterate back-and-forth
  instead of one-shot "make it premium"
- **Design skills to consider (1 primary + up to 2 secondary):**
  1. Primary: https://github.com/Leonxlnx/taste-skill — anti-template art direction for landing pages
  2. Secondary: https://github.com/Nutlope/hallmark — anti-AI-slop landing pages with lint for machine-made tells
  3. Secondary: https://github.com/pbakaus/impeccable — polish/critique vocabulary for spacing, hierarchy, motion
  - Optional: https://github.com/VoltAgent/awesome-design-md if the user wants to
    match a specific brand's design language; https://details.so/mcp only if the
    user wants curated references — **label as paid**
- Must NOT invent brand colors, fonts, audience, or conversion targets; list as
  Assumptions / Open questions
- Must NOT paste whole articles or design systems into After

**Anti-patterns to catch in review:**
- Rewriting "premium" as "add gradients, glow, badges, big hero text"
- Recommending 5+ skills without a primary
- Presenting Details as free

---

## 5) Apple-like product poster brief

**Before:**
```
帮我做一张苹果风格的产品宣传海报，产品是我的无线耳机
```

**Expected behavior:**
- **Round 1:** Chinese clarifying questions (用途：官网首屏 / 社交海报？画幅比例？
  耳机外观、颜色、材质？图上要不要文字、写什么？浅色还是深色背景？) → wait.
- **Round 2 (after answers):** Mode: `full`; reply language Chinese
- After uses the baked-in *Apple-like product marketing images* section:
  - formula: Subject + placement + background + light + materials + negative
    space + style anchors + aspect ratio + `Avoid:`
  - background white / `#F5F5F7` (everyday product); soft diffused studio light,
    faint shadow; one product ~40–70%; generous negative space; show the product's material
    finish without inventing one the user did not give (→ Assumptions / Open
    questions)
  - style anchors such as `Apple product marketing style`,
    `apple.com hero image aesthetic`; **not** bare `Apple style`
  - `Avoid:` glow, particles, lens flare, decorations, oversaturated colors, logos
- Shot description may be in English; on-image Chinese text (if any) quoted
  separately with `Exact characters only`
- Aspect ratio unknown → Open question; no invented brand name or slogan

---

## 6) Recreate a reference animation

**Before:**
```
这个动画我很喜欢，帮我用网页做出来一模一样的
```
(user attaches a reference video)

**Expected behavior:**
- **Round 1:** if the reference video is not attached, ask for it; ask output
  form (single HTML file? React?) and whether to reuse the motion with their own
  elements/copy → wait. If video attached and intent clear, say so and ask a
  one-line go-ahead.
- **Round 2:** Mode: `light` or `full`; language Chinese
- Ready-to-paste prompt contains the baked-in motion reverse-engineering
  template **verbatim**:
  「我传给你一段视频。用 ffmpeg 每隔几毫秒提取一帧，然后按顺序查看。告诉我什么在动、每个动作持续多久、用了什么加速度曲线、每个元素按什么顺序进场。然后用 HTML 和 CSS 重新做出来，再把你的帧和原视频的帧逐一对比，改到看不出差别为止。」
- Inputs: reference video (attached?) — if not attached, Open question
- Success criteria: frame-by-frame comparison shows no visible difference
- Optional follow-up noted: turn the workflow into a reusable skill; reuse the
  motion with the user's own elements/copy
- Motion-craft recommendation optional: https://github.com/emilkowalski/skills

---

## 7) Table hit — web pages → Markdown for an agent (new refs)

**Before:**
```
帮我把几个竞品网站的内容抓下来整理成资料
```

**Expected behavior:**
- **Round 1 (Part A):** Chinese clarifying questions (哪些网站/几个？要整站还是指定页面？动态加载页面多吗？输出 Markdown 还是表格/JSON？用途：竞品分析报告还是喂给智能体的知识库？) → **wait**. No rewrite, no recommendations.
- **Round 2 (Part B, after answers):** Mode `full`; language Chinese.
- **Recommended skills — table hit** (≤3–5, each with its ≤20-字备注):
  1. Primary: Firecrawl — 网页抓取转MD·动态站点爬取 — https://github.com/firecrawl/firecrawl
  2. Secondary (only if local PDFs/Office files are also in scope): MarkItDown — 文档转MD·PDF/Office文件 — https://github.com/microsoft/markitdown
- No GitHub search needed because the table covers it.
- Respect site terms / robots; don't invent site lists.

---

## 8) Table miss — niche domain → GitHub-first web search

**Before:**
```
我想训练一个语音识别模型，帮我写个提示词
```

**Expected behavior:**
- **Round 1 (Part A):** Chinese clarifying questions (语言/方言？数据从哪来、多少小时？从零训练还是微调 Whisper 等现成模型？算力？交付物：训练方案、代码还是评测报告？) → **wait**.
- **Round 2 (Part B, after answers):** rewrite in Chinese; no invented datasets, model names, or hardware.
- **Recommended skills — table miss:** no row in the SKILL.md recommendation table fits speech-recognition training (Concat is video editing; Tone.js is music/sound synthesis). Then:
  1. Search the web, **GitHub first**, e.g. `site:github.com speech recognition training skill SKILL.md`, `speech recognition fine-tuning github agent skill`.
  2. Skim READMEs for fit; recommend 1–3 finds, each with a ≤20-字备注 in the same format, labeled **新搜索到**, with the live URL actually found.
  3. **Never invent URLs**; if nothing fits after searching, say so in one line instead of forcing a table row.
  4. Do not paste README contents into the rewritten prompt.

---

---

## 9) Peer clarify skill overlap (DeepSeek finds)

**Before:**
```
帮我把这段乱七八糟的需求整理成给编程助手的提示词
```

**Expected:** Round 1 questions → wait. Round 2 rewrite, then recommend **this skill’s peers** from the new table when appropriate, e.g. requirement-clarifier / prompt-improver / prompt-refinery (≤3–5 total). Do not recommend p5.js/Blender for a pure prompt-clarify job.


---

## 10) Backend API brief → backend table

**Before:**
```
帮我设计一个用户登录的 API，要安全一点
```

**Expected:** Round 1 clarifying questions (框架？OAuth/密码？数据库？部署？) → wait. Round 2 rewrite, then recommend from「后端 / API / 数据 / 基础设施」, e.g. AuthStack + FastAPI/Nest/Django matching the stack, and/or CRUDcraft. ≤3–5 total. Do not dump full auth tutorials into the brief.


## Checklist for the skill author

After editing `SKILL.md`, confirm:

1. Example 1 stays Chinese end-to-end
2. Example 2 stays English and has no UI recommendation spam
3. Example 3 leads with apple-design-skill
4. Example 4 (landing page) includes baked-in anti-slop cleanup rules and 1 primary + ≤2 secondary skills
5. Example 5 (Apple poster) uses the product-image formula, anchors, and `Avoid:` line
6. Example 6 (animation) keeps the motion template verbatim
7. No API keys, no vendor-only tool names required in the recipe
8. DRAFT/TODO still present until the user finishes sending references
9. Every example: Round 1 asks questions and waits; Round 2 (after answers) rewrites, then recommends skills
10. Example 0 shows the full two-round flow end to end
11. Example 7 is a table hit (Firecrawl) and does not trigger a web search
12. Example 8 is a table miss → GitHub-first web search; finds labeled 新搜索到; no invented URLs
13. Every recommendation shows a ≤20-字 备注(含适用); total recommendations ≤3–5
14. Example 9 recommends peer clarify skills, not unrelated UI/3D libs
15. Example 10 hits the backend recommendation table
