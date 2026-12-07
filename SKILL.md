---
name: prompt-clarify
description: >-
  Clarify-first skill (提示词澄清改写): (1) read the raw prompt, (2) ask
  clarifying questions and wait, (3) rewrite a structured brief in the same
  language with short baked-in norms, (4) recommend ≤3–5 matching skills/repos
  from the compact table, else search the web (GitHub first). Use when the user
  asks to polish, structure, clarify, or rewrite a prompt, or a brief is too
  fuzzy to execute. Never invent answers or URLs.
---

# 提示词澄清改写 · prompt-clarify

Read → clarify & wait → rewrite → recommend. Portable: any agent, no vendor-only tools.

**When to run:** the user asks to polish / structure / clarify / normalize / rewrite a prompt, or the brief is too vague to execute well (then suggest this skill). If the brief is already specific, say so in one line and ask before rewriting.

Deep notes (optional at runtime): `sources.md` in the same folder.

## Workflow (clarify-first, four steps)

**Step 1 — Read.** Read the raw prompt and attachments (files, links, images, videos). Don't rewrite yet. Note the original language (kept in all replies) and what is stated / implied / missing.

**Step 2 — Ask and wait.**
- Use the text-brief checklist to find unclear, missing, or ambiguous points.
- Restate your understanding in 1–3 sentences, then send 3–7 numbered questions, most important first, with options where useful (e.g. "A 官网首屏 / B 社交海报").
- **Stop and wait for the answers.** Don't invent answers or show a "preview" rewrite.
- Skip questions only if the user says so (「直接改」「别问了」), or the brief is clear on every material point (then ask for a one-line go-ahead).
- Partial answers are fine; what is still unknown goes under **Open questions**.

**Step 3 — Rewrite** (only after answers).
- Same language as the original brief.
- **Light:** keep the user's voice, add short structure. **Full:** structured headings when the brief is thin, contradictory, or mixed.
- Never add requirements, metrics, brands, stacks, deadlines, or audiences the user didn't state; label inferences as **Assumptions**.
- Fold in only the matching baked-in norms:
  - every brief → text-brief checklist
  - website / landing / web UI to look better, more premium, less AI → web anti-slop
  - Apple-like product poster / hero / marketing image → Apple product-image norms
  - recreate a reference animation in HTML/CSS → motion template (verbatim)
  - Chinese prose / copy that shouldn't read as AI-written → anti-AI-tone norms

**Step 4 — Recommend** (after the rewrite).
1. Match the clarified project type against the **recommendation table**; pick **at most 3–5** best fits (1 primary + the rest secondary). Each: name + URL + its ≤20-char 备注, plus one sentence on why it fits *this* project.
2. **If no row fits, or coverage is thin → search the web, GitHub first**, e.g. `site:github.com <project-type> skill OR SKILL.md`, `<project-type> github agent skill`. Skim READMEs for fit; recommend finds in the same 备注(≤20字·含适用) format, labeled as 新搜索到.
3. Only use table rows or freshly found live links. **Never invent URLs.** Label paid tools (e.g. Details 付费).
4. Recommend, don't embed: never paste a full design system, HIG, component library, or template pack into the brief.

## Text-brief checklist (baked-in)

Use in Step 2 (what to ask) and Step 3 (what to cover). Slots: Role/stance · Goal · Audience/context · Inputs & facts · Constraints · Output format · Examples · Success criteria · Open questions · Assumptions (labeled) · Non-goals.
- Instructions before long context; clear section breaks.
- Precise constraints ("3–5 sentences") over fluffy ones; positive instructions over bare "don't" lists (image prompts still need an `Avoid:` line).
- State outcome + success bar; don't over-prescribe micro-steps unless a procedure was asked for.
- Keep lean: drop repeated rules.

## Web anti-slop cleanup (baked-in)

For websites / landing pages / web UI wanting "prettier", "more premium", "less AI". Add applicable rules as a short "Visual cleanup rules" list. Long notes: sources.md §Baked norms moved out.
1. Small, consistent type scale; card titles < section headings.
2. Body weight 400, headings 400/500; headings upright.
3. Card / button text ~1px smaller than nearby text.
4. Larger type → tighter letter-spacing; tight line-height on large headings.
5. Breathing room between sections; balanced wrapped headings (no orphan word).
6. Cut decorative labels, badges, redundant buttons.
7. One sans for body, one family for headings; high-quality real photos.
8. Process: start from real references, remix one detail; make variations; fix type/spacing before heavy animation; iterate instead of one-shot "make it premium".

## Apple-like product marketing images (baked-in)

For product posters / hero / marketing images "in Apple style". Core: the Apple look is subtraction. Failure→fix table and 6 scenarios: sources.md §Baked norms moved out.
- **Formula:** Subject + placement + background + light + materials + negative space + style anchors + aspect ratio + `Avoid:`
- **Background:** only white, `#F5F5F7`, or black (everyday → light; Pro → black); no scenes/textures.
- **Light:** soft diffused studio light, faint shadow, optional floor reflection; thin cool rim light on dark.
- **Composition:** one product (or one product in a few colors), ~40–70% of frame, generous negative space.
- **Materials:** show the finish (titanium, aluminum, glass); detail crops OK.
- **Restraint:** `Avoid:` glow, outline, particles, lens flare, decorations, oversaturation, logos.
- **Shot description in English**; on-image Chinese text quoted separately + `Exact characters only`.
- **Anchors:** `Apple product marketing style`, `apple.com hero image aesthetic`, `Apple keynote aesthetic`; avoid bare `Apple style` (draws a literal iPhone/logo).
- **In-image type:** headline ≤8 chars; title `#1D1D1F`, subtitle `#6E6E73`; one family, ≤2 weights, title ~2× subtitle; ≥8% margins; space between CJK and Latin/numbers (`22 小时`); strict layout → text-free plate, add type in Figma/Canva/Keynote.
- **Iterate:** one variable per turn.

## Motion reverse-engineering prompt (baked-in)

For "make / copy / recreate this animation" or an attached reference animation video. Put the template **verbatim** into the ready-to-paste prompt and list the reference video as an input (add a translation only if the brief isn't Chinese). Details: sources.md §Baked norms moved out.

```
我传给你一段视频。用 ffmpeg 每隔几毫秒提取一帧，然后按顺序查看。告诉我什么在动、每个动作持续多久、用了什么加速度曲线、每个元素按什么顺序进场。然后用 HTML 和 CSS 重新做出来，再把你的帧和原视频的帧逐一对比，改到看不出差别为止。
```

## Chinese anti-AI-tone writing (baked-in)

For Chinese prose/copy that should not read as AI-written (「去 AI 味」). Full detection/review → recommend lieflat-less-ai-tone (CC BY-NC 4.0).
- No 翻案腔 (「不是 A 而是 B」「与其说…不如说…」): state the judgment directly.
- No announcement colons (「一句话总结：」) or throat-clearing (「说白了」「先说结论」).
- Translationese: long pre-modifiers; 「当……时」 fronts; 「对于……来说」 shells; signpost 「然而，」「因此，」「此外，」.
- Dense 「、」 lists; identical adjacent sentence skeletons; renaming one concept; every paragraph echoing the last keyword.
- Minimal edits: keep facts, hedges, quotes, structure.
- Don't "fix": numbered headings, 「这意味着」, rhetorical questions, buzzword blacklists.

## Recommendation table

Step 4 source. Each 备注 ≤20 字, says what project it fits. Cryptowluha's 20 animation repos are merged here (duplicates once; all 20 in sources.md §cryptowluha). Peer clarify/rewrite skills (DeepSeek research, 2026-12-08) lead the table.

### 提示词澄清 / 改写 / 技能推荐

| 备注(≤20字·含适用) | 名称 | URL |
| --- | --- | --- |
| 模糊需求澄清提问写规格 | requirement-clarifier | https://github.com/kj648/requirement-clarifier |
| 复杂任务前深度需求澄清 | deep-requirements-clarifier | https://github.com/SUFE-Chaoyi/deep-requirements-clarifier |
| 模糊提示词澄清再改写 | prompt-improver | https://github.com/No1Hoo/prompt-improver-skill |
| 已有提示词润色不扩写 | talki prompt-optimizer | https://github.com/talki-io/prompt-optimizer |
| 提示词精炼审计打分 | prompt-refinery | https://github.com/Zheng-long1114/prompt-refinery |
| 多框架提示词架构改进 | prompt-architect | https://github.com/ckelsoe/prompt-architect |
| 产品预检防做错方向 | product-mode | https://github.com/sohaibt/product-mode |
| 技能推荐顾问匹配 | skill-advisor | https://github.com/Azusa725/skill-advisor |
| 工程访谈式澄清提问 | mattpocock/skills | https://github.com/mattpocock/skills |
| Codex官方技能目录 | openai/skills | https://github.com/openai/skills |
| 中文计算机概念防误触 | VibeSkill | https://github.com/CooStack/VibeSkill |

### UI / 网页 / 动效

| 备注(≤20字·含适用) | 名称 | URL |
| --- | --- | --- |
| 苹果HIG规范审查·跨端客户端 | dickwu/apple-design-skill | https://github.com/dickwu/apple-design-skill |
| 网页动效手感·苹果风流体交互 | emilkowalski/skills（含 `apple-design`） | https://github.com/emilkowalski/skills |
| React网页液态玻璃·iOS26控件 | glisse | https://github.com/0kzh/glisse |
| 多端UI设计·配色字体组件库 | ui-ux-pro-max-skill | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill |
| 复刻大厂品牌风格·DESIGN.md | awesome-design-md | https://github.com/VoltAgent/awesome-design-md |
| 官网落地页·去AI模板味审美 | taste-skill | https://github.com/Leonxlnx/taste-skill |
| 页面打磨点评·去AI感设计质检 | Impeccable | https://github.com/pbakaus/impeccable |
| 落地页去AI塑料感·主题与检查 | hallmark | https://github.com/Nutlope/hallmark |
| 个性化网页视觉·摆脱模板布局 | anthropics frontend-design | https://github.com/anthropics/skills/tree/main/skills/frontend-design |
| React+Tailwind基础组件系统 | shadcn/ui | https://github.com/shadcn-ui/ui |
| React网页动效库·弹簧手势过渡 | Motion | https://github.com/motiondivision/motion |
| 营销落地页现成动画React组件 | Magic UI | https://github.com/magicuidesign/magicui |
| 动画节奏缓动·迪士尼动画原则 | motion-design-skill | https://github.com/LottieFiles/motion-design-skill |
| 精选网页区块动画参考（付费） | Details MCP | https://details.so/mcp |
| 电影感滚动驱动站模板·提示词（付费） | Scrolltide | https://scrolltide.co |
| 给网址拆解复刻整站代码 | ai-website-cloner-template | https://github.com/JCodesMore/ai-website-cloner-template |
| AI设计工作台·原型网页幻灯片 | OpenDesign | https://github.com/nexu-io/open-design |


### 代码动画 / 插画 / 配色 / 声音 / 审查 / 渲染

Libraries more often than agent skills; recommend as implementation tools. Loop: Brief → build → critique → fix → repeat.

| 备注(≤20字·含适用) | 名称 | URL |
| --- | --- | --- |
| 代码画角色·生成艺术·创意编程 | p5.js | https://github.com/processing/p5.js |
| 画布逐帧绘制·导出图片序列 | canvas-sketch | https://github.com/mattdesl/canvas-sketch |
| 手绘草图风图形·插画感网页 | Rough.js | https://github.com/rough-stuff/rough |
| 压感笔触·手写签名涂鸦 | perfect-freehand | https://github.com/steveruizok/perfect-freehand |
| 扁平伪3D插画·轻量立体图形 | Zdog | https://github.com/metafizzy/zdog |
| SVG线条自绘动画·描边书写 | Vivus | https://github.com/maxwellito/vivus |
| 自定义缓动曲线·动画加速度 | bezier-easing | https://github.com/gre/bezier-easing |
| 爆发礼花弹出动效·网页微动画 | mo.js | https://github.com/mojs/mojs |
| 配色方案·渐变与色阶生成 | chroma.js | https://github.com/gka/chroma.js |
| 画面颗粒辉光·WebGL后期特效 | vfx-js | https://github.com/fand/vfx-js |
| 代码写配乐·网页音效合成 | Tone.js | https://github.com/Tonejs/Tone.js |
| 逐帧截图审查·网页自动化测试 | Playwright | https://github.com/microsoft/playwright |
| 性能追踪查卡顿·浏览器调试 | Chrome DevTools MCP | https://github.com/ChromeDevTools/chrome-devtools-mcp |
| 画布逐帧录制成视频 | CCapture.js | https://github.com/spite/ccapture.js |
| React代码生成视频·动画成片 | Remotion | https://github.com/remotion-dev/remotion |

- Cryptowluha overlaps (Taste, Hallmark, Motion Design Skill, Emil's Skills, Impeccable) are in the UI table.

### 图示 / 幻灯片 / 图像 / 视频 / 3D

| 备注(≤20字·含适用) | 名称 | URL |
| --- | --- | --- |
| 交互式架构图·一页方案讲解 | archify | https://github.com/tt-a1i/archify |
| 杂志编辑风图表·静态信息图 | diagram-design | https://github.com/cathrynlavery/diagram-design |
| HTML网页幻灯片·PPT转网页 | frontend-slides | https://github.com/zarazhangrui/frontend-slides |
| 视频剪辑字幕配音·智能体剪辑 | Concat | https://github.com/jub0t/Concat |
| 3D建模零件外壳·导出GLB/STL | Forma | https://github.com/wrong-nebula/forma |
| 完整三维软件·建模渲染动画 | Blender（源码镜像） | https://github.com/blender/blender |
| 图像超分放大·老图视频修复 | Real-ESRGAN | https://github.com/xinntao/Real-ESRGAN |

- Apple-like product images → baked-in section; reference-animation recreation → motion template.

### 后端 / API / 数据 / 基础设施

| 备注(≤20字·含适用) | 名称 | URL |
| --- | --- | --- |
| FastAPI官方API路由校验鉴权 | FastAPI agent skill | https://github.com/fastapi/fastapi/tree/master/fastapi/.agents/skills/fastapi |
| Prisma数据模型迁移与查询 | Prisma skills | https://github.com/prisma/orm/blob/main/skills/README.md |
| NestJS生产级API技能包 | nestjs-agent-skills | https://github.com/imnaeem/nestjs-agent-skills |
| SpringBoot后端与消息队列 | spring-boot-skills | https://github.com/Dancan254/spring-boot-skills |
| Django/DRF后端技能包 | django-claude-setup | https://github.com/ristemingov/django-claude-setup |
| 登录鉴权SSO与RBAC | AuthStack | https://github.com/scalekit-inc/authstack |
| 安全CRUD与库表迁移 | CRUDcraft | https://github.com/GitRavz/CRUDcraft |
| Redis异步队列与后端架构 | OrchestKit | https://github.com/yonatangross/orchestkit |
| 多框架后端全栈技能 | youlai-skills | https://github.com/youlaitech/youlai-skills |
| Nest与Prisma原子技能 | agents-inc/skills | https://github.com/agents-inc/skills |
| 后端API演进与架构 | magnus agent-skills | https://github.com/magnus919/agent-skills |
| Docker/K8s应用部署生成 | AIWG deploy-gen | https://github.com/jmagly/aiwg/blob/main/agentic/code/addons/aiwg-utils/skills/deploy-gen/SKILL.md |

### 写作 / 工程 / 文档 / 网页数据 / 思考

| 备注(≤20字·含适用) | 名称 | URL |
| --- | --- | --- |
| 中文文案去AI味·检测改写复测 | lieflat-less-ai-tone | https://github.com/larashero3-dotcom/lieflat-less-ai-tone |
| 工程开发流程·TDD调试协作 | superpowers | https://github.com/obra/superpowers |
| 中文触发词工程流程协作 | superpowers-cn | https://github.com/jnlk-cn/superpowers-cn |
| 代码库理解·调用依赖图谱 | CodeGraph | https://github.com/colbymchenry/codegraph |
| 文档转MD·PDF/Office文件 | MarkItDown | https://github.com/microsoft/markitdown |
| 网页抓取转MD·动态站点爬取 | Firecrawl | https://github.com/firecrawl/firecrawl |
| 日常助理提示词范例·生活工作 | muse-skills | https://github.com/jasonbitsmith/muse-skills |
| 理清思路·内容共创·品牌判断 | cyber-xiaowan 赛博小晚 | https://github.com/cyberxiaowan/cyber-xiaowan |

Install commands and per-repo notes: sources.md.

## Output template

Both replies in the language of the original brief.

**Part A — Clarification reply (Step 2):**
1. **Before:** raw brief
2. **How I understood it:** 1–3 sentences, no additions
3. **Clarifying questions:** numbered, 3–7, most important first
4. **Next:** one line: after you answer, I'll rewrite and recommend skills

No rewrite, no recommendations in Part A.

**Part B — Rewrite reply (Steps 3–4):**
1. **Mode:** `light` / `full`
2. **Before**
3. **User's answers:** short recap
4. **After:** Goal · Role (opt.) · Audience/context · Inputs & facts · Constraints · the one matching baked-in rules block (short) · Output format · Examples (opt.) · Success criteria · Non-goals · Open questions · Assumptions
5. **Gaps filled**
6. **Ready-to-paste prompt** (After alone)
7. **Recommended skills:** ≤3–5, name + URL + 备注(≤20字·含适用) + why; from table, or 新搜索到 (GitHub first)

## Self-check

- [ ] Part A: read raw prompt, asked about real gaps, stopped to wait, no rewrite/recommendations, no invented answers
- [ ] Part B: user answered (or waived); output language = original; answers reflected; inferences labeled
- [ ] Matching baked-in norms included (anti-slop / Apple image formula + `Avoid:` / motion template verbatim / anti-AI-tone)
- [ ] Recommendations after rewrite: ≤3–5, match project type; table miss → web search, GitHub first; no invented URLs; paid labeled
- [ ] No design system / HIG / template pack pasted; Apple HIG/cross-platform → dickwu; web Apple fluid motion → emilkowalski/skills (`apple-design`)

## Non-goals

- Jailbreaks / safety bypasses; pasting long copyrighted guides, articles, or HIG pages
- Replacing a design skill; auto-installing skills; messaging via proprietary APIs
- Changing the user's intent while "improving"; skipping clarification by guessing
- Copying other sites, brands, or Apple trademarks into commercial work

## Maintenance

- [ ] Incorporate further user-sent reference URLs when they arrive
- [ ] Re-verify recommendation URLs and install commands periodically
- [ ] Run `self-test.md` after large table changes
