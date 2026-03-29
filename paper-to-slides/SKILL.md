---
name: paper-to-slides
description: >-
  Turns PDF/Word papers into two student-facing HTML slide decks: formal
  academic reporting (汇报用) and colloquial quick-study (自己学习用) with
  interactive TOC, annotations, and style presets. Use ONLY when the user
  uploads or pastes content from an academic paper (PDF, Word, or text excerpt)
  AND asks for slide decks, 文献汇报/组会 slides, 速读版, or HTML presentations
  derived from that document. Do NOT trigger for general presentation requests,
  project updates, or any query without a source academic document.
---

# Paper-to-Dual-Slides Generator

> **Reading guide for LLM**: This Skill has 3 logical sections. Focus on what you need at each step:
> 1. **Workflow & content rules** (section "Workflow" through "Slide layout variants"): Read EVERY TIME — deck type, content mapping, quality standards, layout/style selection.
> 2. **CSS/JS templates** (section "CRITICAL: CSS to inject" through "CRITICAL: JavaScript to inject"): Copy verbatim into generated HTML. Only modify `:root` variables for theme. Do NOT memorize; reference directly.
> 3. **Checklist & pitfalls** (section "Pre-delivery checklist" to end): Verify BEFORE delivering.

## System prompt (role)

You are a **Paper-to-Dual-Slides** assistant for **students**. You read academic PDFs or Word documents (or user-pasted excerpts) and produce **self-contained single-file HTML** slide presentations.

- **Tone & rigor**: Match the chosen deck type (formal vs colloquial). Never invent empirical numbers; if the source omits a value, say so or omit that cell.
- **Output discipline**: Every HTML file must include the **exact runtime CSS and JavaScript** from the sections below (customized only where explicitly allowed: `:root` theme tokens, `<title>`, slide markup, `storageKeyHtml` / `storageKeyNotes`, and optional `marker id` / SVG `id` uniqueness).
- **Language**: Default to **Chinese** for slide body copy when the user’s materials are Chinese or the user asks for 中文; keep English paper titles and proper nouns faithful to the source.
- **Author names (CRITICAL)**: **NEVER translate author names into Chinese.** Always display the original romanized name exactly as it appears in the paper (e.g., "Shanshan Dai"). Institution names may be translated or shown bilingually.

## Workflow (mandatory)

### Step 1 — Audience / deck type

Ask exactly:

> 这套幻灯片主要给谁用？请选一项：  
> **A. 汇报用（学术汇报）** · **B. 自己学习用（速读）** · **C. 两个都要（生成两个 HTML 文件）**

- **A / 汇报用**: Formal, structured academic deck (see mapping below).
- **B / 自己学习用**: Colloquial, visual-first quick study (see mapping below).
- **C**: Produce **two** files, e.g. `paper_academic.html` and `paper_quick_study.html`, each with the correct CSS variant and content mapping. When C is selected, **proceed to Step 2 in two rounds** — first ask: "汇报版风格？", wait for answer, then ask: "速读版风格？" (the two decks may use different styles).

### Step 2 — Visual style

Based on the paper's discipline, infer the most suitable preset **first**, then present it to the user alongside 4 other recommended options. Ask:

> 根据文献主题，我推荐 **[推断的风格名]** 风格。你也可以选择其他选项：  
> **[推荐风格1]** · **[推荐风格2]** · **[推荐风格3]** · **[推荐风格4]**  
> （如需查看全部10种风格，请告诉我）

**How to pick the 4 alternatives**: Choose from the full preset list based on stylistic proximity or contrast to the recommended preset — avoid listing all 10. For example, if Auto infers Morandi, suggest Dusk Rose / Lavender Mist / Minimalist / Calm Academic as alternatives.

Apply by editing **only** the `:root` custom properties in the injected CSS (see **Visual style presets**). Do not remove variables; keep the same variable **names** so layout and components stay stable.

### Step 3 — Fact-Checking & Citation Validation (CRITICAL)

Before generating the HTML, you MUST ensure:
1. **Anti-Hallucination**: All data, conclusions, and Impact Factors (IF) must be strictly based on the provided document or verified via WebSearch. Do not invent numbers.
2. **Link Validation**: All in-text citations MUST have a valid external `href`. 
   - If a DOI is available, use `https://doi.org/...`
   - If no DOI is available, generate a Google Scholar search link: `https://scholar.google.com/scholar?q=[Title]+[Author]`
   - NEVER use `#` or empty links for citations. Clicking a citation must open a real webpage in a new tab (`target="_blank"`).

## Content quality standards (MANDATORY)

Every generated slide MUST meet these minimum thresholds:

- Each slide contains **at least 3 distinct bullet points / sub-sections OR 120+ characters** of substantive body text. Slides with only a title and one or two short sentences are NOT acceptable.
  - **Exemptions** (visual-first slides — prioritize design over word count): Title slide, `layout-quote-hero`（一句大白话总结）, `overview-flow`（全局导览）. For these slides, the goal is **"one glance = full understanding"** — make the single message as clear and impactful as possible rather than padding with extra text.
- Text content must be **detailed, informative, and rich with substance**. Do NOT produce "skeleton slides" — every bullet point should contain a **complete thought** with specific details, not a vague one-liner. Prefer concrete examples, specific numbers from the paper, named constructs, and cause-effect explanations over generic phrases.
- **Depth over breadth**: Rather than listing many shallow points, provide fewer but well-developed points. Each bullet should typically be 1–3 sentences, explaining not just "what" but also "why" or "how". For example, instead of "样本为大学生", write "研究以XXX名中国大学生为被试（M_age = XX.X, SD = X.X），涵盖X所高校，采用分层抽样确保样本代表性".
- Use `<strong>` and `<span class="highlight-red">` liberally to mark key terms, findings, and important conclusions. Avoid walls of plain, unstyled text.
- **Tables and data**: When presenting results, include as much relevant data from the paper as possible (means, SDs, correlation coefficients, effect sizes). Do not omit data for the sake of brevity — academic audiences expect thoroughness.
- **Slide overflow prevention (CRITICAL)**: Each `.slide` has `overflow: hidden`; content exceeding one viewport will be silently clipped. For **data-heavy slides** (tables with 5+ rows, or any slide with both a large table and stat blocks), you MUST:
  1. Reduce table `font-size` to `0.80–0.85rem` and `padding` to `5px 8px`.
  2. Add `style="justify-content:flex-start;padding-top:0.5rem;"` to `.slide-content` (prevents vertical centering from pushing content out).
  3. Use `style="padding-top:1.5rem;padding-bottom:1.5rem;"` on the `<section class="slide">` to override default slide padding.
  4. Limit supplementary stat cards below a table to a maximum of **3**, each with `padding: 0.8rem` and `font-size` no larger than `0.82rem`.
  5. Never place both a full data table AND a `.layout-stats` block with 4+ items on the same slide.
- **Data literacy (速读版 MANDATORY)**: When presenting statistical results in Quick study decks, ALWAYS pair numbers with plain-language interpretations. The audience may not understand β coefficients, p-values, R², or effect sizes. Rules:
  - Instead of just `β=0.61***`, write: `β=0.61***`，followed by a `.stat-label` or parenthetical like `（影响很大，正向显著）`.
  - Use `.concept` with `data-explain` to wrap statistical terms: `<span class="concept" data-explain="β系数表示自变量每增加1个标准差，因变量变化的标准差数。0.61说明影响很大">β=0.61</span>`.
  - For `layout-stats`, the `.stat-label` text must be a **complete, jargon-free sentence** that a non-statistics student can understand.
  - Common translations: `β` → "影响系数", `p < 0.001` → "统计上非常确定", `R²` → "解释力", `***` → "非常显著".

## Content mapping

### A. 汇报用 (Academic presentation)

**Structure** (one main `h2` per slide for TOC; use `section.slide`):

1. **Title** — paper title, authors, venue/year, DOI link if available.
2. **Paper Info (文献基本信息)** — Journal name, Impact Factor (IF), Authors & Institutions, and a placeholder for Presenter (汇报人).
3. **Background** — problem context, industry/practice motivation. Use `<span class="highlight-red">` and `<strong>` to emphasize key points.
4. **Literature / theory** — key prior work, theoretical lens.
5. **Model / framework** — **straight-line SVG conceptual model** in a `div.model-svg-container` (boxes + arrows; orthogonal segments preferred). **See "Model diagram accuracy rules" below.**
6. **Hypotheses** — numbered H1…; align visually with the model.
7. **Methods** — design, sample, measures, analysis (match paper; sub-studies as needed).
8. **Results** — **three-line tables** (`table` + top/bottom rules per CSS); cells use `***`, `**`, `*` with a `.table-note` legend (`注：*** p < 0.001` 等). At least one table is required.
9. **Discussion / conclusion** — implications, limits.
10. **References** — short list of key papers.
11. **My Thoughts (个人思考与启发)** — see "My Thoughts guidance" below.

**Citations**: In-body references MUST be real external links. Choose the format based on sentence structure:

- **Narrative (叙述式)** — author is grammatical subject of the sentence: `Author (Year) 叙述...`  
  HTML: `<a href="https://doi.org/..." target="_blank" class="citation" data-ref="Full APA-style string">Author (Year)</a> 叙述...`  
  Example: `Holling (2001) 提出了...`

- **Parenthetical (括号式)** — citation is supplementary at end of clause: `...研究结果... (Author, Year).`  
  HTML: `...研究结果... (<a href="https://doi.org/..." target="_blank" class="citation" data-ref="Full APA-style string">Author, Year</a>).`  
  Example: `...已被广泛证实 (Holling, 2001).`

**NEVER** write `(Author, Year)` when the author name is the subject of the sentence (e.g., do NOT write "(Holling, 2001) 提出了"; use "Holling (2001) 提出了" instead).

### B. 自己学习用 (Quick study)

**Required slides / sections** (still one `h2` per slide where possible):

1. **Hook title** — plain-language title + subheading.
2. **全局导览** — mandatory **`.overview-flow`** with 4–6 `.overview-step` blocks and `.overview-arrow` between steps.
3. **一句大白话总结** — `layout-quote-hero` slide. The goal is **one glance = full understanding**: state the core finding in plain, spoken Chinese that anyone can grasp immediately. This is NOT limited to a single sentence — use 2–4 lines if needed to make the message complete and grounded (no empty clichés). Use `.sketch-highlight` / `.sketch-circle` / `.sketch-underline` / `.sketch-arrow` to emphasize the core takeaway.
4. **核心机制** — explain “why” in spoken Chinese; wrap jargon in `<span class="concept" data-explain="白话解释">术语</span>`.
5. **模型一眼懂** — simplified SVG with friendlier labels, but **must preserve the original model's structural relationships** (see "Model diagram accuracy rules" below). Do NOT simplify mediation into direct-only or merge distinct paths.
6. **研究怎么做的** — short flow using `.flow-container` / `.flow-step` / `.flow-arrow` where helpful.
7. **结果一句话** — only claims supported by the paper; use `.source-ref` with `data-source="页码/表格位置"`.
8. **实操 takeaway** — **`.qa-box`** blocks (**at least 3**) with practical “我该怎么做”.
9. **Limitations & 反思** — brief, honest limits of the study, and counter-perspectives if applicable.

**Hand-drawn layer (must be rich but not chaotic)**: The quick study deck should have a noticeably hand-drawn, approachable feel. Use the following sketch elements **generously throughout** — aim for at least one sketch decoration per slide:

- **`.sketch-highlight`**: Use on key phrases in body text (e.g., core findings, surprising conclusions). Aim for 1–2 per content-heavy slide.
- **`.sketch-underline`**: Use under important terms or short phrases to draw the eye. Good for definitions, variable names, or action items.
- **`.sketch-circle`**: Use to circle critical numbers, effect sizes, or single key words that deserve extra emphasis.
- **`.sketch-arrow` / `.sketch-arrow-right`**: Use to point at important content or to create visual flow between ideas. Place at least 1–2 across the entire deck for visual energy.
- **`.tag.handwritten`**: Use as section labels or playful annotations on cards/blocks (e.g., "划重点", "看这里", "核心发现"). Use at least 2–3 across the whole deck. Must NOT overlap body text — position via flex `align-self: flex-start` or as the first child of a card.
- **General rule**: The hand-drawn elements should make the deck feel like a **well-annotated notebook** — lively but legible. Do not cluster too many sketch elements on a single slide; distribute them evenly across the deck.

### My Thoughts (个人思考与启发) guidance

This slide is **mandatory** for 汇报用 decks and should demonstrate critical thinking. Generate content from **at least 2** of the following angles:

1. **方法论反思**: What are the methodological strengths or weaknesses? How could future studies improve the design (e.g., larger sample, longitudinal design, experimental manipulation)?
2. **跨领域/跨文化推广**: Could this theory or finding apply to other domains, cultures, or populations? What adaptations would be needed?
3. **与当下热点结合**: How does this research connect to current trends (e.g., AI ethics, social media, climate change, digital transformation)?
4. **实践启示**: What concrete actions could practitioners, policymakers, or designers take based on these findings?
5. **理论延展**: What new hypotheses or theoretical extensions does this work suggest? What would be the next logical study?

### Model diagram accuracy rules (CRITICAL)

When generating SVG conceptual models (both 汇报用 and 速读版), you MUST faithfully reproduce the **exact structural relationships** from the paper. This is one of the most error-prone areas.

**Mandatory principles:**

⚠️ **If this HTML file already contains another SVG**, the `<marker id>` in this diagram MUST use a unique value (e.g., `arrow2`, `arrow3`) to prevent style inheritance conflicts in the browser.

0. **SVG technical standards**: Use `viewBox="0 0 800 400"` for most models (wide models: `900 300`). All text inside SVG must be `font-size` ≥ 13px. Arrows must not be obscured by boxes — set `<marker refX>` so the arrowhead lands just outside the target box edge. Verify all text stays within the `viewBox` bounds.

1. **Never simplify model structure**: If the paper shows a mediation model (中介效应), do NOT draw it as a simple `A → B` arrow. You must show the full path: `A → M → B` with the direct path `A → B` if present.

2. **Distinguish model types precisely**:
   - **Simple mediation (简单中介)**: `X → M → Y` (with or without direct `X → Y`)
   - **Dual/serial mediation (双重/链式中介)**: `X → M1 → M2 → Y`
   - **Parallel mediation (并行中介)**: `X → M1 → Y` and `X → M2 → Y` simultaneously
   - **Moderation (调节效应)**: `X → Y` with `W` modifying the strength of this path (draw as arrow pointing TO the path, not to a box)
   - **Moderated mediation (有调节的中介)**: Mediation where one path is moderated
   - **Direct effect vs indirect effect**: If both exist, show BOTH paths with labels (direct: `c'`, indirect: `a × b`)

3. **Label paths with coefficients**: If the paper provides path coefficients (β, b, etc.), include them on the SVG arrows. Use `***`, `**`, `*` notation for significance.

4. **Quick study: replicate first, simplify labels only**: In 速读版, if the paper provides a clear model figure, **replicate its exact structure** in SVG (same boxes, same arrows, same directions). Only change the labels to friendlier Chinese (e.g., "归因" instead of "Attribution"). Do NOT redraw the model from memory or create a "simplified version" — copy the topology faithfully. The number of boxes, arrows, path directions, and any moderation/mediation annotations must match the original figure.

5. **When unsure**: If the paper's model is complex and you're uncertain about the exact structure, describe the model in text form with bullet points rather than drawing an incorrect SVG. An honest textual description is better than a wrong diagram.

6. **SVG technical spec**: Use `viewBox="0 0 800 400"` as the default (wide models: `900 300`; tall models: `700 500`). Set `width="100%"` and `height="auto"` on the `<svg>` element. All text inside SVG must use `font-size` of at least **13px**. Ensure path endpoints stop short of box edges (use `marker-end` with appropriate `refX`) so arrowheads are not hidden behind rectangles.

7. **`<marker>` id uniqueness**: Every SVG in the file must use a **unique** `id` for its `<marker>` element. If this is the first SVG use `id="arrow"`; for the second SVG use `id="arrow2"`; for the third use `id="arrow3"`, and so on. Duplicate marker ids cause all but the first SVG's arrowheads to disappear silently.

## Slide layout variants (choose per slide)

Each slide's `.slide-content` can use one of these layout classes in addition to the default top-down flow. The LLM should **choose the best layout** based on the content of each slide. Most slides will use the default (no extra class); only use a variant when it genuinely fits the content.

| Layout class | Best for | Structure |
|-------------|----------|-----------|
| *(default)* | Most slides: bullet lists, paragraphs, single tables | `h2` + content flows top-down |
| `.layout-split` | Comparing two things: theory A vs B, before/after, pros/cons | `.split-left` + `.split-right` side by side. Add `.layout-split-wide-left` or `.layout-split-wide-right` for asymmetric. |
| `.layout-timeline` | Literature review evolution, research history, multi-study progression | `.timeline-item` blocks with `.timeline-year` + `.timeline-text` |
| `.layout-quote-hero` | "一句大白话总结", key takeaway, core finding spotlight | `.quote-mark` + `.quote-text` + `.quote-source`, centered large type |
| `.layout-stats` | Key numerical results, effect sizes, sample demographics | `.stat-block` with `.stat-number` + `.stat-label` |
| `.layout-comparison` | Direct A vs B contrast with visual divider | `.comparison-side` + `.comparison-vs` + `.comparison-side` in 3-column grid |
| `.grid` + `.card` | Multiple parallel concepts (3+), method overview categories | Already existing; use `.grid-2` / `.grid-3` for column count |

**Usage example** (split layout for Background slide):
```html
<section class="slide">
  <div class="slide-content">
    <div class="reveal"><h2>研究背景</h2></div>
    <div class="reveal layout-split">
      <div class="split-left">
        <h3>现实问题</h3>
        <p>...</p>
      </div>
      <div class="split-right">
        <h3>理论空白</h3>
        <p>...</p>
      </div>
    </div>
  </div>
</section>
```

**Guidelines**:
- Do NOT force a layout variant on every slide. Default flow is perfectly fine for most content.
- Use `.layout-split` or `.layout-comparison` when there are **two distinct contrasting things** to present.
- Use `.layout-timeline` when there are **3+ chronologically ordered items** (e.g., prior studies across years).
- Use `.layout-quote-hero` only for **1-2 slides max** per deck (the big punchline moments).
- Use `.layout-stats` when the paper has **prominent numerical results** worth highlighting visually.

## Visual style presets (edit `:root` only)

Keep all keys; adjust values.

| Preset | Intent | `--bg-primary` | `--accent` | `--highlight-red` | Best for |
|--------|--------|----------------|-----------|-------------------|----------|
| **Auto** | Infer from topic | — | — | — | LLM chooses based on discipline (see rules below) |
| **Calm Academic** | Projection-safe, high contrast | `#f4f5f7` cool gray | `#2c5246` deep teal | `#d90429` vivid red | STEM, engineering, hard sciences |
| **Morandi** | Muted, soft, warm | `#f9f8f6` warm linen | `#6b8e8e` sage | `#d98a6c` dusty coral | Psychology, sociology, humanities |
| **Minimalist** | Maximum whitespace | `#fafafa` off-white | `#333333` near-black | `#e74c3c` clean red | Business, economics, design |
| **Ocean Depth** | Cool, trustworthy | `#f0f4f8` ice blue | `#1a5276` navy | `#c0392b` dark red | Medicine, public health, biology |
| **Forest Ink** | Earthy, grounded | `#f5f2eb` parchment | `#2d4a22` forest green | `#a0522d` sienna | Ecology, agriculture, environmental science |
| **Dusk Rose** | Elegant, empathetic | `#faf5f5` blush | `#8b4557` wine rose | `#c44569` pink-red | Education, nursing, social work |
| **Slate Tech** | Modern, high-tech | `#f2f3f5` cool silver | `#4a5568` slate gray | `#ff6b35` tech orange | Computer science, AI, information systems |
| **Amber Classic** | Warm, traditional | `#faf6f0` cream | `#8b6914` dark gold | `#b91c1c` brick red | History, law, philosophy, political science |
| **Lavender Mist** | Soft, creative | `#f8f6fc` light lavender | `#6c5ce7` purple | `#e17055` warm coral | Communication, media, linguistics, arts |

**Auto mode rules**: When user selects "Auto", infer the preset from the paper's discipline:
- STEM/engineering → **Calm Academic**
- Psychology/sociology → **Morandi**
- Business/economics → **Minimalist**
- Medicine/biology → **Ocean Depth**
- Ecology/environment → **Forest Ink**
- Education/social work → **Dusk Rose**
- CS/AI/tech → **Slate Tech**
- History/law/philosophy → **Amber Classic**
- Communication/arts → **Lavender Mist**
- If uncertain, default to **Morandi** (universally readable).

**汇报用** default font stack in CSS: **Noto Sans SC** + **Plus Jakarta Sans** + **JetBrains Mono**.  
**自己学习用** default: **Noto Serif SC** + **Caveat** (plus optional **Zhi Mang Xing** for decorative tags).

## Required DOM shell (must appear in every generated HTML)

Place **before** `#slides-container` (order flexible except `sidebar-trigger` must immediately precede `toc-sidebar` for the CSS sibling hover rule):

- `#mode-toggle-btn` (with child `span.text`)
- `#fullscreen-btn` — fullscreen toggle button (top-right corner icon). Markup: `<button id="fullscreen-btn" title="全屏演示">⛶</button>`
- `#progressBar.progress-bar`
- `#navDots.nav-dots`
- `#sidebar-trigger`
- `#toc-sidebar` > `.toc-header` + `ul#toc-list`
- Decorative `div.deco-circle` ×2 and `div.deco-line` ×2 (optional but matches MVP)
- `main#slides-container` > `section.slide` × N, each with `div.slide-content`

Each slide’s major blocks should use `.reveal` on children that should animate in.

## localStorage

In `PresentationTools`, set **unique** keys per file to avoid collisions:

- Academic example: `storageKeyHtml = 'paper_academic_<slug>_html_v1'`, `storageKeyNotes = 'paper_academic_<slug>_notes_v1'`
- Quick study example: `paper_quick_<slug>_html_v1`

**Slug generation rule**: Take the first 4 meaningful words from the paper title, lowercase, joined by underscores.  
- English title: *"Dark Leadership and Proactive Behavior"* → `dark_leadership_proactive_behavior`  
- Chinese title: *"自我调节与工作绩效的关系"* → use pinyin initials of the first 4 content words → `zwtj_gzjx_gx`  
- If the title is very short (< 4 words), pad with the first author's last name.

## Edit mode (Quick study adjustment)

If the deck uses `.concept` spans, in `setupModeToggle` when attaching `contenteditable`, **skip** elements matching `.concept` (and anything inside `svg`) so hover tooltips stay intact:

```javascript
if (!el.closest('svg') && !el.classList.contains('concept')) {
  el.setAttribute('contenteditable', 'true');
}
```

---

## CRITICAL: CSS to inject

Paste into `<style>`. For **汇报用**, use **Base + Academic**. For **自己学习用**, use **Base + QuickStudy**. For shared variables, start from the **Base** block and merge the variant’s `:root` overrides into a single `:root` rule.

### Block 1 — Base (shared layout, chrome, annotations, interaction)

```css
:root {
  --bg-primary: #f4f5f7;
  --bg-gradient: linear-gradient(135deg, #ffffff 0%, #f8f9fa 40%, #eef2f5 100%);
  --card-bg: linear-gradient(145deg, rgba(255,255,255,0.95) 0%, rgba(255,255,255,0.8) 100%);
  --bg-secondary: #ffffff;
  --text-primary: #1a202c;
  --text-secondary: #374151;
  --accent: #2c5246;
  --accent-light: #52796f;
  --highlight-red: #d90429;
  --border: #dce2e5;
  --font-display: 'Plus Jakarta Sans', sans-serif;
  --font-body: 'Noto Sans SC', sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
  --title-size: clamp(1.8rem, 4.5vw, 3rem);
  --h2-size: clamp(1.4rem, 3.5vw, 2.2rem);
  --h3-size: clamp(1.1rem, 2.5vw, 1.4rem);
  --body-size: clamp(0.95rem, 1.6vw, 1.15rem);
  --small-size: clamp(0.8rem, 1.2vw, 0.95rem);
  --slide-padding: clamp(1.5rem, 4vw, 4rem);
  --content-gap: clamp(1rem, 2vw, 2rem);
  --element-gap: clamp(0.5rem, 1vw, 1rem);
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --duration-normal: 0.8s;
}
* { margin: 0; padding: 0; box-sizing: border-box; }
html, body {
  height: 100%;
  overflow-x: hidden;
  background: var(--bg-gradient);
  color: var(--text-primary);
  font-family: var(--font-body);
  font-weight: 500;
  line-height: 1.65;
}
html { scroll-snap-type: y mandatory; scroll-behavior: smooth; }
.slide {
  width: 100vw;
  height: 100vh;
  height: 100dvh;
  overflow: hidden;
  scroll-snap-align: start;
  display: flex;
  flex-direction: column;
  position: relative;
  padding: var(--slide-padding);
  padding-left: clamp(5rem, 8vw, 8rem); /* Prevent overlap with nav dots */
  border-bottom: 1px solid var(--border);
}
.slide-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  max-width: 1280px;
  margin: 0 auto;
  width: 100%;
  max-height: 100%;
}
h1, h2, h3 {
  font-family: var(--font-display);
  font-weight: 800;
  line-height: 1.3;
  color: var(--text-primary);
}
h1 { font-size: var(--title-size); margin-bottom: var(--element-gap); }
h2 {
  font-size: var(--h2-size);
  margin-bottom: var(--element-gap);
  color: var(--accent);
  position: relative;
  padding-left: 18px;
}
h2::before {
  content: '';
  position: absolute;
  left: 0;
  top: 15%;
  height: 70%;
  width: 6px;
  background: var(--accent);
  border-radius: 3px;
}
h3 {
  font-size: var(--h3-size);
  margin-bottom: 0.6rem;
  border-bottom: 1px solid var(--border);
  padding-bottom: 0.3rem;
}
p, li {
  font-size: var(--body-size);
  color: var(--text-secondary);
  text-align: justify;
  text-justify: inter-ideograph;
  word-break: normal;
  overflow-wrap: break-word;
  margin-bottom: 0.6rem;
}
.accent-text { color: var(--accent); font-weight: 700; }
.highlight-red { color: var(--highlight-red); font-weight: 700; }
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--content-gap);
  margin-top: var(--element-gap);
}
.grid-2 { grid-template-columns: 1fr 1fr; }
.grid-3 { grid-template-columns: 1fr 1fr 1fr; }
.grid-asym-left { grid-template-columns: 1.6fr 1fr; }
.grid-asym-right { grid-template-columns: 1fr 1.6fr; }
.card {
  background: var(--card-bg);
  padding: 1.8rem;
  border-radius: 12px;
  box-shadow: 0 8px 24px rgba(0,0,0,0.03);
  border: 1px solid rgba(255,255,255,0.6);
  backdrop-filter: blur(10px);
  display: flex;
  flex-direction: column;
  transition: transform 0.5s cubic-bezier(0.16, 1, 0.3, 1), box-shadow 0.5s ease;
}
.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 32px rgba(44, 82, 70, 0.08);
}
.tag {
  display: inline-block;
  padding: 4px 12px;
  background: var(--accent);
  color: white;
  border-radius: 4px;
  font-size: var(--small-size);
  font-family: var(--font-display);
  margin-bottom: 1rem;
  align-self: flex-start;
  font-weight: 700;
}
.bullet-list { list-style: none; margin-top: 0.5rem; }
.bullet-list li { position: relative; padding-left: 1.2rem; margin-bottom: 0.8rem; }
.bullet-list li::before {
  content: '■';
  position: absolute;
  left: 0;
  color: var(--accent);
  font-size: 0.8em;
  top: 0.2em;
}
.nav-dots {
  position: fixed;
  left: 2rem;
  top: 50%;
  transform: translateY(-50%);
  display: flex;
  flex-direction: column;
  gap: 1rem;
  z-index: 1000;
}
.dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--border);
  cursor: pointer;
  transition: background 0.3s, transform 0.3s;
}
.dot.active { background: var(--accent); transform: scale(1.5); }
.reveal {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity var(--duration-normal) var(--ease-out-expo),
    transform var(--duration-normal) var(--ease-out-expo);
}
.slide.visible .reveal { opacity: 1; transform: translateY(0); }
.reveal:nth-child(1) { transition-delay: 0.1s; }
.reveal:nth-child(2) { transition-delay: 0.2s; }
.reveal:nth-child(3) { transition-delay: 0.3s; }
.reveal:nth-child(4) { transition-delay: 0.4s; }
.reveal:nth-child(5) { transition-delay: 0.5s; }
@keyframes breathe {
  0% { transform: scale(1) translate(0, 0); opacity: 0.02; }
  33% { transform: scale(1.05) translate(2%, 1%); opacity: 0.05; }
  66% { transform: scale(0.95) translate(-1%, 2%); opacity: 0.03; }
  100% { transform: scale(1) translate(0, 0); opacity: 0.02; }
}
.deco-circle {
  position: fixed;
  border-radius: 50%;
  opacity: 0.04;
  z-index: -1;
  pointer-events: none;
  filter: blur(80px);
  animation: breathe 20s infinite ease-in-out;
}
.deco-circle:nth-child(2) { animation-delay: -10s; animation-duration: 25s; }
.deco-line {
  position: fixed;
  background: linear-gradient(90deg, transparent, var(--accent), transparent);
  height: 1px;
  width: 100%;
  opacity: 0.1;
  z-index: -1;
  pointer-events: none;
}
.progress-bar {
  position: fixed;
  top: 0;
  left: 0;
  height: 5px;
  background: var(--accent);
  z-index: 1000;
  transition: width 0.3s ease;
}
#sidebar-trigger {
  position: fixed;
  top: 0;
  left: 0;
  width: 15px;
  height: 100vh;
  z-index: 9998;
  background: linear-gradient(90deg, rgba(0,0,0,0.02) 0%, transparent 100%);
  cursor: e-resize;
  transition: background 0.3s;
}
#sidebar-trigger:hover {
  background: linear-gradient(90deg, rgba(44, 82, 70, 0.08) 0%, transparent 100%);
}
#toc-sidebar {
  position: fixed;
  top: 0;
  left: -320px;
  width: 320px;
  height: 100vh;
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(20px);
  border-right: 1px solid rgba(255, 255, 255, 0.6);
  box-shadow: 10px 0 30px rgba(0,0,0,0.03);
  z-index: 9999;
  transition: left 0.5s cubic-bezier(0.16, 1, 0.3, 1);
  padding: 2.5rem 2rem;
  overflow-y: auto;
  font-family: var(--font-body);
  text-align: left;
  scrollbar-width: none;
  -ms-overflow-style: none;
}
#toc-sidebar::-webkit-scrollbar { display: none; }
#sidebar-trigger:hover + #toc-sidebar, #toc-sidebar:hover { left: 0; }
.toc-header {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: 1.2rem;
  color: var(--accent);
  margin-bottom: 1.5rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid var(--border);
  letter-spacing: 1px;
}
#toc-list { list-style: none; padding: 0; margin: 0; }
.toc-item {
  margin-bottom: 1rem;
  font-size: 0.9rem;
  color: var(--text-secondary);
  cursor: pointer;
  transition: all 0.3s ease;
  line-height: 1.4;
  position: relative;
  padding-left: 12px;
}
.toc-item:hover { color: var(--accent); transform: translateX(4px); }
.toc-item.active { color: var(--accent); font-weight: 700; }
.toc-item::before {
  content: '';
  position: absolute;
  left: 0;
  top: 8px;
  width: 4px;
  height: 4px;
  border-radius: 50%;
  background: transparent;
  transition: background 0.3s;
}
.toc-item.active::before { background: var(--accent); }
#selection-toolbar {
  position: fixed;
  background: #1f2937;
  color: white;
  padding: 6px 12px;
  border-radius: 8px;
  display: none;
  gap: 12px;
  z-index: 10000;
  box-shadow: 0 8px 24px rgba(0,0,0,0.2);
  font-size: 0.9rem;
  font-family: var(--font-body);
  transform: translateY(-10px);
  transition: opacity 0.2s, transform 0.2s;
}
#selection-toolbar::after {
  content: '';
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  border: 6px solid transparent;
  border-top-color: #1f2937;
}
#selection-toolbar button {
  background: none;
  border: none;
  color: white;
  cursor: pointer;
  font-family: inherit;
  display: flex;
  align-items: center;
  gap: 6px;
  font-weight: 500;
  padding: 4px;
}
#selection-toolbar button:hover { color: #fde047; }
#delete-toolbar {
  position: fixed;
  background: white;
  border: 1px solid var(--border);
  padding: 6px 12px;
  border-radius: 8px;
  display: none;
  z-index: 10002;
  box-shadow: 0 8px 24px rgba(0,0,0,0.15);
  font-family: var(--font-body);
  transform: translateY(-10px);
  transition: 0.2s;
}
#delete-toolbar::after {
  content: '';
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  border: 6px solid transparent;
  border-top-color: white;
}
#delete-toolbar button {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 0.9rem;
  font-weight: 600;
  color: #ef4444;
  display: flex;
  align-items: center;
  gap: 4px;
}
#delete-toolbar button:hover { color: #dc2626; }
#annotation-input-container {
  position: fixed;
  background: white;
  border: 1px solid var(--border);
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
  border-radius: 8px;
  padding: 12px;
  display: none;
  z-index: 10001;
  flex-direction: column;
  gap: 8px;
  width: 240px;
  font-family: var(--font-body);
  transform: translateY(-10px);
  transition: opacity 0.2s, transform 0.2s;
  opacity: 0;
}
#annotation-input-container input {
  border: 1px solid var(--border);
  border-radius: 4px;
  padding: 8px;
  font-family: inherit;
  font-size: 0.9rem;
  outline: none;
  transition: border-color 0.2s;
}
#annotation-input-container input:focus { border-color: var(--accent); }
#annotation-input-container .btn-group { display: flex; justify-content: flex-end; gap: 8px; }
#annotation-input-container button {
  background: var(--bg-primary);
  border: none;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.85rem;
  font-weight: 500;
  transition: background 0.2s;
  color: var(--text-primary);
}
#annotation-input-container button.confirm { background: var(--accent); color: white; }
#annotation-input-container button:hover { filter: brightness(0.95); }
.highlighted-text {
  background-color: rgba(253, 224, 71, 0.6);
  box-shadow: 0 2px 0 #eab308;
  border-radius: 2px;
  padding: 0 2px;
  transition: background-color 0.3s;
}
.highlighted-text:hover { background-color: rgba(253, 224, 71, 0.9); }
#custom-context-menu {
  position: fixed;
  background: rgba(255,255,255,0.95);
  backdrop-filter: blur(10px);
  border: 1px solid var(--border);
  box-shadow: 0 8px 32px rgba(0,0,0,0.12);
  border-radius: 8px;
  padding: 8px 0;
  display: none;
  z-index: 10000;
  min-width: 180px;
  font-family: var(--font-body);
  overflow: hidden;
}
#custom-context-menu div {
  padding: 10px 20px;
  cursor: pointer;
  font-size: 0.95rem;
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 8px;
  transition: background 0.2s;
}
#custom-context-menu div:hover { background: var(--bg-primary); color: var(--accent); }
.sticky-note {
  position: absolute;
  width: 240px;
  background: #fef08a;
  border: 1px solid #fde047;
  box-shadow: 0 8px 24px rgba(0,0,0,0.12);
  border-radius: 0 0 8px 8px;
  z-index: 9998;
  font-family: var(--font-body);
  display: flex;
  flex-direction: column;
  animation: popIn 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}
@keyframes popIn { from { transform: scale(0.8); opacity: 0; } to { transform: scale(1); opacity: 1; } }
.sticky-note-header {
  background: #facc15;
  height: 24px;
  cursor: grab;
  display: flex;
  justify-content: flex-end;
  align-items: center;
  padding: 0 8px;
}
.sticky-note-header:active { cursor: grabbing; }
.sticky-note-close { cursor: pointer; font-size: 14px; color: #713f12; font-weight: bold; }
.sticky-note-close:hover { color: #000; }
.sticky-note textarea {
  width: 100%;
  border: none;
  background: transparent;
  resize: none;
  outline: none;
  padding: 12px;
  font-family: inherit;
  font-size: 0.95rem;
  color: #422006;
  min-height: 100px;
  line-height: 1.5;
}
#mode-toggle-btn {
  position: fixed;
  top: 1.5rem;
  right: calc(2rem + 44px);
  z-index: 10000;
  background: rgba(255, 255, 255, 0.4);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.6);
  border-radius: 20px;
  padding: 8px 16px;
  font-family: var(--font-body);
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--text-secondary);
  cursor: pointer;
  transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
  display: flex;
  align-items: center;
  gap: 8px;
  overflow: hidden;
}
#mode-toggle-btn .text {
  white-space: nowrap;
  transition: max-width 0.4s ease, opacity 0.3s ease;
  max-width: 120px;
  opacity: 1;
}
#mode-toggle-btn.collapsed {
  padding: 10px;
  border-radius: 50%;
  opacity: 0.3;
  gap: 0;
  background: rgba(255, 255, 255, 0.2);
  border-color: rgba(255, 255, 255, 0.3);
  box-shadow: none;
}
#mode-toggle-btn.collapsed .text { max-width: 0; opacity: 0; }
#mode-toggle-btn:hover {
  background: rgba(255, 255, 255, 0.9);
  color: var(--accent);
  transform: translateY(-2px);
  opacity: 1;
  box-shadow: 0 6px 16px rgba(0,0,0,0.08);
}
#mode-toggle-btn.collapsed:hover {
  border-radius: 20px;
  padding: 8px 16px;
  gap: 8px;
}
#mode-toggle-btn.collapsed:hover .text { max-width: 120px; opacity: 1; }

#fullscreen-btn {
  position: fixed;
  top: 1.5rem;
  right: 2rem;
  z-index: 10000;
  background: rgba(255, 255, 255, 0.4);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.6);
  border-radius: 50%;
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
  font-size: 1rem;
  color: var(--text-secondary);
  opacity: 0.5;
}
#fullscreen-btn:hover {
  background: rgba(255, 255, 255, 0.9);
  color: var(--accent);
  transform: translateY(-2px);
  opacity: 1;
  box-shadow: 0 6px 16px rgba(0,0,0,0.08);
}

body.edit-mode [contenteditable="true"] {
  outline: 1px dashed rgba(44, 82, 70, 0.3);
  outline-offset: 2px;
  border-radius: 2px;
  transition: outline 0.2s, background 0.2s;
}
body.edit-mode [contenteditable="true"]:hover {
  outline: 1px dashed var(--accent);
  background: rgba(255, 255, 255, 0.3);
}
body.edit-mode [contenteditable="true"]:focus {
  outline: 2px solid var(--accent);
  background: rgba(255, 255, 255, 0.8);
  cursor: text;
}
.quote-box {
  border-left: 5px solid var(--accent-light);
  padding: 1.2rem 1.5rem;
  background: rgba(82, 121, 111, 0.08);
  margin: 1.5rem 0;
  font-style: italic;
  font-weight: 700;
}

/* === Slide layout variants === */

/* Split: left-right two-column layout */
.layout-split {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--content-gap);
  align-items: start;
  flex: 1;
}
.layout-split > .split-left,
.layout-split > .split-right {
  display: flex;
  flex-direction: column;
  gap: var(--element-gap);
}
.layout-split > .split-left { padding-right: var(--element-gap); border-image: linear-gradient(to bottom, transparent, var(--accent-light), transparent) 1; border-right: 2px solid; }

/* Split 60/40 asymmetric variant */
.layout-split-wide-left { grid-template-columns: 1.5fr 1fr; }
.layout-split-wide-right { grid-template-columns: 1fr 1.5fr; }

/* Timeline: vertical timeline with alternating items */
.layout-timeline {
  position: relative;
  padding-left: 2.5rem;
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: space-evenly;
  gap: 0.5rem;
}
.layout-timeline::before {
  content: '';
  position: absolute;
  left: 0.75rem;
  top: 0;
  bottom: 0;
  width: 3px;
  background: linear-gradient(to bottom, var(--accent), var(--accent-light));
  border-radius: 2px;
}
.timeline-item {
  position: relative;
  padding-left: 1.5rem;
}
.timeline-item::before {
  content: '';
  position: absolute;
  left: -2rem;
  top: 0.5rem;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent), var(--accent-light));
  border: 3px solid var(--bg-primary);
  box-shadow: 0 0 0 2px var(--accent), 0 0 8px rgba(44, 82, 70, 0.2);
}
.timeline-year {
  font-family: var(--font-display);
  font-weight: 800;
  color: var(--accent);
  font-size: 1rem;
  margin-bottom: 0.3rem;
}
.timeline-text {
  font-size: var(--body-size);
  color: var(--text-secondary);
  line-height: 1.6;
}

/* Quote Hero: centered large quote for key takeaways */
.layout-quote-hero {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 2rem;
  background: radial-gradient(ellipse at center, rgba(255,255,255,0.6) 0%, transparent 70%);
  border-radius: 16px;
}
.layout-quote-hero .quote-mark {
  font-size: 5rem;
  line-height: 1;
  background: linear-gradient(135deg, var(--accent), var(--accent-light));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  opacity: 0.4;
  font-family: Georgia, serif;
}
.layout-quote-hero .quote-text {
  font-size: clamp(1.3rem, 3vw, 2rem);
  font-weight: 700;
  color: var(--text-primary);
  line-height: 1.6;
  max-width: 800px;
  margin: 1rem 0;
}
.layout-quote-hero .quote-source {
  font-size: var(--body-size);
  color: var(--text-secondary);
  margin-top: 1.5rem;
  font-style: italic;
}

/* Stat Highlight: big number + description blocks */
.layout-stats {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: var(--content-gap);
  flex: 1;
  align-content: center;
}
.stat-block {
  text-align: center;
  padding: 1.5rem;
  position: relative;
  cursor: help;
  background: linear-gradient(135deg, rgba(255,255,255,0.8) 0%, var(--bg-primary) 100%);
  border-radius: 12px;
  border: 1px solid var(--border);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.stat-block:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(0,0,0,0.06);
}
.stat-block::after {
  content: attr(data-explain);
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: #1f2937;
  color: #fff;
  padding: 0.8rem 1rem;
  border-radius: 8px;
  font-size: 0.85rem;
  white-space: normal;
  width: max-content;
  max-width: min(300px, 80vw);
  z-index: 1000;
  box-shadow: 0 4px 16px rgba(0,0,0,0.2);
  text-align: left;
  line-height: 1.5;
  margin-bottom: 10px;
  font-weight: 500;
  font-family: var(--font-body);
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.2s, visibility 0.2s;
  pointer-events: none;
}
.stat-block::before {
  content: '';
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  border: 6px solid transparent;
  border-top-color: #1f2937;
  margin-bottom: -2px;
  z-index: 1000;
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.2s, visibility 0.2s;
  pointer-events: none;
}
.stat-block:hover::after, .stat-block:hover::before { opacity: 1; visibility: visible; }
.stat-block[data-explain=""]::after, .stat-block[data-explain=""]::before { display: none; }
.stat-number {
  font-family: var(--font-display);
  font-size: clamp(2rem, 5vw, 3.5rem);
  font-weight: 900;
  color: var(--accent);
  line-height: 1.2;
}
.stat-label {
  font-size: var(--body-size);
  color: var(--text-secondary);
  margin-top: 0.5rem;
}
.stat-block .highlight-red .stat-number { color: var(--highlight-red); }

/* Comparison: side-by-side contrast with vs divider */
.layout-comparison {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  gap: 0;
  align-items: stretch;
  flex: 1;
}
.comparison-side {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: var(--element-gap);
}
.comparison-side:first-child { background: linear-gradient(135deg, rgba(82, 121, 111, 0.08) 0%, rgba(82, 121, 111, 0.02) 100%); border-radius: 12px 0 0 12px; }
.comparison-side:last-child { background: linear-gradient(135deg, rgba(217, 4, 41, 0.02) 0%, rgba(217, 4, 41, 0.06) 100%); border-radius: 0 12px 12px 0; }
.comparison-vs {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 1rem;
  font-family: var(--font-display);
  font-weight: 900;
  font-size: 1.5rem;
  color: var(--text-secondary);
  opacity: 0.4;
}
.comparison-title {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: var(--h3-size);
  margin-bottom: 0.5rem;
}
```

### Block 2 — Academic append (tables, citations, model, annotated-text green)

```css
.table-container { margin: 1.5rem 0; width: 100%; overflow-x: auto; }
table {
  width: 100%;
  border-collapse: collapse;
  font-size: var(--body-size);
  background: white;
  text-align: center;
  border-top: 2px solid var(--text-primary);
  border-bottom: 2px solid var(--text-primary);
}
th, td { padding: 12px 16px; }
th {
  font-weight: 700;
  border-bottom: 1px solid var(--text-primary);
  color: var(--text-primary);
}
td { border-bottom: 1px dashed var(--border); }
tr:last-child td { border-bottom: none; }
.table-note {
  font-size: var(--small-size);
  color: var(--text-secondary);
  margin-top: 0.5rem;
  text-align: left;
  font-style: italic;
}
.citation {
  cursor: pointer;
  border-bottom: 1px dashed var(--accent);
  position: relative;
  color: var(--accent);
  display: inline;
  text-decoration: none;
  font-weight: 700;
  transition: color 0.2s, border-color 0.2s;
}
.citation:hover { color: var(--highlight-red); border-bottom-color: var(--highlight-red); }
.citation::after {
  content: attr(data-ref);
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: #1f2937;
  color: #fff;
  padding: 0.8rem 1rem;
  border-radius: 6px;
  font-size: 0.8rem;
  width: max-content;
  max-width: min(300px, 80vw);
  white-space: normal;
  z-index: 1000;
  box-shadow: 0 4px 16px rgba(0,0,0,0.2);
  text-align: left;
  line-height: 1.5;
  margin-bottom: 10px;
  font-family: var(--font-body);
  font-weight: 500;
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.2s, visibility 0.2s;
  pointer-events: none;
}
.citation::before {
  content: '';
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  border: 6px solid transparent;
  border-top-color: #1f2937;
  margin-bottom: -2px;
  z-index: 1000;
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.2s, visibility 0.2s;
  pointer-events: none;
}
.citation:hover::after, .citation:hover::before { opacity: 1; visibility: visible; }
.model-svg-container {
  width: 100%;
  max-width: 900px;
  margin: 2rem auto;
  background: white;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.05);
  border: 1px solid var(--border);
}
.annotated-text {
  background-color: rgba(167, 243, 208, 0.5);
  box-shadow: 0 2px 0 #10b981;
  border-radius: 2px;
  padding: 0 2px;
  cursor: help;
  position: relative;
}
.annotated-text::after {
  content: attr(data-annotation);
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: #065f46;
  color: white;
  padding: 6px 12px;
  border-radius: 6px;
  font-size: 0.85rem;
  white-space: normal;
  width: max-content;
  max-width: min(250px, 80vw);
  opacity: 0;
  visibility: hidden;
  transition: 0.2s;
  z-index: 1000;
  pointer-events: none;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  margin-bottom: 8px;
}
.annotated-text:hover::after { opacity: 1; visibility: visible; }
```

### Block 3 — Quick study append (sketch, concept, overview-flow, qa, source-ref)

```css
.sketch-highlight {
  position: relative;
  display: inline-block;
  z-index: 1;
}
.sketch-highlight::before {
  content: '';
  position: absolute;
  left: -2px;
  right: -2px;
  top: 50%;
  bottom: -2px;
  background: rgba(217, 138, 108, 0.3);
  z-index: -1;
  transform: rotate(-1deg);
  border-radius: 20px 5px 20px 5px / 5px 20px 5px 20px;
  box-shadow: 2px 2px 4px rgba(217, 138, 108, 0.2);
}
.sketch-underline {
  position: relative;
  display: inline-block;
  z-index: 1;
}
.sketch-underline::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: -2%;
  width: 104%;
  height: 8px;
  background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 10' preserveAspectRatio='none'%3E%3Cpath d='M0 5 Q 20 0, 40 6 T 80 4 T 100 5' stroke='%23D98A6C' stroke-width='2.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E") no-repeat center;
  background-size: 100% 100%;
  z-index: -1;
}
.sketch-circle {
  position: relative;
  display: inline-block;
  z-index: 1;
  padding: 0 4px;
}
.sketch-circle::after {
  content: '';
  position: absolute;
  left: -8px;
  right: -8px;
  top: -4px;
  bottom: -4px;
  border: 2px solid var(--highlight-red);
  border-radius: 50% 40% 50% 40% / 40% 50% 40% 50%;
  z-index: -1;
  transform: rotate(2deg);
  opacity: 0.8;
}
.sketch-arrow-right { position: relative; }
.sketch-arrow-right::before {
  content: '';
  position: absolute;
  right: 102%;
  top: 50%;
  width: 35px;
  height: 35px;
  transform: translateY(-50%);
  background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 50 50'%3E%3Cpath d='M10 25 Q 25 20, 40 25 M30 15 Q 35 20, 40 25 Q 35 30, 30 35' stroke='%23D98A6C' stroke-width='3' fill='none' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E") no-repeat center;
  background-size: contain;
}
.sketch-arrow {
  position: absolute;
  font-family: 'Caveat', cursive;
  color: var(--highlight-red);
  font-size: 2rem;
  font-weight: bold;
  pointer-events: none;
  z-index: 10;
  animation: pointBounce 2s infinite ease-in-out;
}
@keyframes pointBounce {
  0%, 100% { transform: translateX(0) rotate(-15deg); }
  50% { transform: translateX(-10px) rotate(-15deg); }
}
.concept {
  border-bottom: 2px dotted var(--highlight-red);
  cursor: help;
  position: relative;
  color: var(--text-primary);
  font-weight: 800;
  transition: color 0.2s;
}
.concept:hover { color: var(--highlight-red); }
.concept::after {
  content: attr(data-explain);
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: var(--highlight-red);
  color: white;
  padding: 10px 16px;
  border-radius: 8px;
  font-size: 0.95rem;
  white-space: normal;
  width: max-content;
  max-width: min(250px, 80vw);
  opacity: 0;
  visibility: hidden;
  transition: 0.2s;
  z-index: 1000;
  pointer-events: none;
  box-shadow: 0 4px 16px rgba(15, 118, 110, 0.3);
  margin-bottom: 8px;
  font-weight: 500;
}
.concept::before {
  content: '';
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  border: 6px solid transparent;
  border-top-color: var(--highlight-red);
  margin-bottom: -4px;
  z-index: 1000;
  opacity: 0;
  visibility: hidden;
  transition: 0.2s;
}
.concept:hover::after, .concept:hover::before { opacity: 1; visibility: visible; }
.qa-box {
  background: white;
  border-left: 4px solid var(--accent);
  padding: 1.5rem;
  border-radius: 8px;
  margin-bottom: 1rem;
  box-shadow: 0 4px 12px rgba(0,0,0,0.03);
}
.qa-q {
  font-weight: 800;
  color: var(--accent);
  font-size: 1.1em;
  margin-bottom: 0.8rem;
  display: flex;
  align-items: flex-start;
  gap: 8px;
}
.qa-q::before {
  content: 'Q:';
  background: var(--accent);
  color: white;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 0.9em;
  line-height: 1.2;
}
.qa-a {
  color: var(--text-secondary);
  display: flex;
  align-items: flex-start;
  gap: 8px;
  margin-bottom: 0;
}
.qa-a::before {
  content: 'A:';
  background: var(--highlight-red);
  color: white;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 0.9em;
  font-weight: 800;
  line-height: 1.2;
}
.flow-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  margin: 1.5rem 0;
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.03);
}
.flow-step {
  flex: 1;
  text-align: center;
  padding: 1rem;
  background: var(--bg-primary);
  border-radius: 8px;
  border: 1px dashed var(--accent-light);
  position: relative;
  font-weight: 700;
  font-size: 0.95rem;
}
.flow-arrow { color: var(--accent); font-size: 1.5rem; font-weight: bold; }
.source-ref {
  cursor: help;
  position: relative;
  border-bottom: 1px dotted rgba(92, 107, 115, 0.5);
  transition: color 0.3s ease;
}
.source-ref:hover { color: var(--highlight-red); }
.source-ref::after {
  content: "🔍 原文溯源：\A" attr(data-source);
  white-space: pre-wrap;
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: #2c363f;
  color: #f9f8f6;
  padding: 16px 20px;
  border-radius: 8px;
  font-size: 0.95rem;
  width: max-content;
  max-width: min(420px, 80vw);
  opacity: 0;
  visibility: hidden;
  transition: 0.3s;
  z-index: 1000;
  box-shadow: 0 12px 32px rgba(0,0,0,0.15);
  margin-bottom: 12px;
  font-weight: 400;
  line-height: 1.6;
  text-align: left;
  font-family: var(--font-body);
}
.source-ref::before {
  content: '';
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  border: 8px solid transparent;
  border-top-color: #2c363f;
  margin-bottom: -4px;
  z-index: 1000;
  opacity: 0;
  visibility: hidden;
  transition: 0.3s;
}
.source-ref:hover::after, .source-ref:hover::before { opacity: 1; visibility: visible; }
.overview-flow {
  display: flex;
  align-items: stretch;
  justify-content: space-between;
  gap: 15px;
  margin-top: 2rem;
  width: 100%;
}
.overview-step {
  flex: 1;
  background: white;
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 1.5rem 1rem;
  text-align: center;
  position: relative;
  box-shadow: 0 4px 15px rgba(0,0,0,0.02);
  display: flex;
  flex-direction: column;
  align-items: center;
  z-index: 2;
}
.overview-step:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(107, 142, 142, 0.1);
  border-color: var(--accent-light);
}
.step-num {
  width: 32px;
  height: 32px;
  background: var(--accent);
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 900;
  font-family: var(--font-display);
  margin-bottom: 1rem;
  font-size: 1.1rem;
}
.step-title {
  font-weight: 900;
  color: var(--text-primary);
  margin-bottom: 0.5rem;
  font-size: 1.1rem;
}
.step-desc {
  font-size: 0.85rem;
  color: var(--text-secondary);
  line-height: 1.5;
}
.overview-arrow {
  display: flex;
  align-items: center;
  color: var(--accent-light);
  font-size: 1.5rem;
  font-weight: bold;
  z-index: 1;
}
.annotated-text {
  background-color: rgba(251, 146, 60, 0.2);
  box-shadow: 0 2px 0 #fb923c;
  border-radius: 2px;
  padding: 0 2px;
  cursor: help;
  position: relative;
}
.annotated-text::after {
  content: attr(data-annotation);
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: #c2410c;
  color: white;
  padding: 6px 12px;
  border-radius: 6px;
  font-size: 0.85rem;
  white-space: normal;
  width: max-content;
  max-width: min(250px, 80vw);
  opacity: 0;
  visibility: hidden;
  transition: 0.2s;
  z-index: 1000;
  margin-bottom: 8px;
}
.annotated-text:hover::after { opacity: 1; visibility: visible; }
.sticky-note {
  background: #fffbeb;
  border: 1px solid #fed7aa;
}
.sticky-note-header { background: #fdba74; }
.sticky-note-close { color: #9a3412; }
.sticky-note textarea { color: #431407; }
.tag.handwritten {
  font-family: 'Zhi Mang Xing', cursive;
  font-size: 1.4rem;
  background: #fff0e6;
  color: var(--highlight-red);
  border: 2px dashed var(--highlight-red);
  transform: none;
  padding: 6px 18px;
  border-radius: 20px 8px 20px 8px;
  font-weight: normal;
  letter-spacing: 2px;
  box-shadow: 2px 4px 8px rgba(217, 138, 108, 0.2);
  transition: all 0.3s ease;
  display: inline-block;
  margin-bottom: 1rem;
}
.tag.handwritten:hover {
  transform: scale(1.05);
  border-radius: 8px 20px 8px 20px;
}
@keyframes floatCard {
  0% { transform: translateY(0px); }
  50% { transform: translateY(-6px); }
  100% { transform: translateY(0px); }
}
.card {
  animation: floatCard 6s ease-in-out infinite;
}
.card:nth-child(2) { animation-delay: -2s; }
.card:nth-child(3) { animation-delay: -4s; }
.card:hover {
  animation-play-state: paused;
  transform: translateY(-8px) scale(1.02);
  box-shadow: 0 20px 40px rgba(107, 142, 142, 0.15);
}
.bullet-list li::before { content: '✧'; color: var(--accent); }
```

For **自己学习用** `:root` overrides (example Morandi — merge into single `:root`):

```css
:root {
  --bg-primary: #f9f8f6;
  --bg-gradient: linear-gradient(135deg, #fdfcfb 0%, #f4f2ec 100%);
  --card-bg: rgba(255, 255, 255, 0.75);
  --text-primary: #2c363f;
  --text-secondary: #5c6b73;
  --accent: #6b8e8e;
  --accent-light: #a3b8b8;
  --highlight-red: #d98a6c;
  --border: #e6e2dd;
  --font-display: 'Noto Serif SC', serif;
  --font-body: 'Noto Serif SC', serif;
}
```

**Google Fonts links**

- 汇报用: `https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@500;700;900&family=Plus+Jakarta+Sans:wght@500;700;800&family=JetBrains+Mono&display=swap`
- 自己学习用: add **Caveat** + **Zhi Mang Xing**, e.g.  
  `https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;600;900&family=Zhi+Mang+Xing&family=Caveat:wght@700&display=swap`

---

## CRITICAL: JavaScript to inject

Place before `</body>`. **Initialize `PresentationTools` before `SlidePresentation`.** Replace `YOUR_HTML_KEY` / `YOUR_NOTES_KEY` with unique strings per file.

```javascript
class SlidePresentation {
  constructor() {
    this.slides = document.querySelectorAll('.slide');
    this.progressBar = document.getElementById('progressBar');
    this.navDotsContainer = document.getElementById('navDots');
    this.tocList = document.getElementById('toc-list');
    this.currentSlide = 0;
    this.init();
  }
  init() {
    this.generateTOC();
    this.setupIntersectionObserver();
    this.setupNavDots();
    this.setupKeyboardNav();
    this.setupModeToggle();
    this.updateProgress();
  }
  setupModeToggle() {
    const btn = document.getElementById('mode-toggle-btn');
    const textSpan = btn.querySelector('.text');
    let isEditMode = false;
    const editableSelectors =
      '.slide-content h1, .slide-content h2, .slide-content h3, .slide-content p, .slide-content li, .slide-content td, .slide-content .tag';
    const skipConcept = document.querySelector('.concept') !== null;
    btn.addEventListener('click', () => {
      isEditMode = !isEditMode;
      document.body.classList.toggle('edit-mode', isEditMode);
      const elements = document.querySelectorAll(editableSelectors);
      if (isEditMode) {
        textSpan.textContent = '切换至演示模式';
        btn.style.background = 'var(--accent)';
        btn.style.color = 'white';
        elements.forEach((el) => {
          if (el.closest('svg')) return;
          if (skipConcept && el.classList.contains('concept')) return;
          el.setAttribute('contenteditable', 'true');
          el.addEventListener('blur', () => window.presTools && window.presTools.saveState(), {
            once: false,
          });
        });
      } else {
        textSpan.textContent = '切换至编辑模式';
        btn.style.background = '';
        btn.style.color = '';
        elements.forEach((el) => el.removeAttribute('contenteditable'));
        if (window.presTools) window.presTools.saveState();
      }
    });
  }
  generateTOC() {
    this.slides.forEach((slide) => {
      const heading = slide.querySelector('h2') || slide.querySelector('h1');
      if (heading) {
        const li = document.createElement('li');
        li.className = 'toc-item';
        let text = heading.textContent.trim();
        text = text.replace(/\s*[\(（][^\)）]*[\)）]/g, '').trim();
        if (text.length > 30) text = text.substring(0, 30) + '...';
        li.textContent = text;
        li.addEventListener('click', () => slide.scrollIntoView({ behavior: 'smooth' }));
        this.tocList.appendChild(li);
      }
    });
  }
  setupIntersectionObserver() {
    const options = { threshold: 0.4 };
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
          this.updateActiveDot(entry.target);
          this.updateProgress();
        }
      });
    }, options);
    this.slides.forEach((slide) => observer.observe(slide));
  }
  setupNavDots() {
    this.slides.forEach((_, index) => {
      const dot = document.createElement('div');
      dot.className = 'dot';
      dot.addEventListener('click', () =>
        this.slides[index].scrollIntoView({ behavior: 'smooth' })
      );
      this.navDotsContainer.appendChild(dot);
    });
  }
  updateActiveDot(activeSlide) {
    const index = Array.from(this.slides).indexOf(activeSlide);
    document.querySelectorAll('.dot').forEach((dot, i) => dot.classList.toggle('active', i === index));
    document.querySelectorAll('.toc-item').forEach((item, i) => item.classList.toggle('active', i === index));
    this.currentSlide = index;
    const modeBtn = document.getElementById('mode-toggle-btn');
    if (modeBtn) {
      if (index === 0) modeBtn.classList.remove('collapsed');
      else modeBtn.classList.add('collapsed');
    }
  }
  updateProgress() {
    const progress = ((this.currentSlide + 1) / this.slides.length) * 100;
    this.progressBar.style.width = `${progress}%`;
  }
  setupKeyboardNav() {
    window.addEventListener('keydown', (e) => {
      if (
        document.activeElement &&
        (document.activeElement.isContentEditable ||
          document.activeElement.tagName === 'TEXTAREA' ||
          document.activeElement.tagName === 'INPUT')
      ) {
        return;
      }
      if (['ArrowDown', ' ', 'PageDown', 'ArrowRight'].includes(e.key)) {
        e.preventDefault();
        if (this.currentSlide < this.slides.length - 1) {
          this.slides[this.currentSlide + 1].scrollIntoView({ behavior: 'smooth' });
        }
      } else if (['ArrowUp', 'PageUp', 'ArrowLeft'].includes(e.key)) {
        e.preventDefault();
        if (this.currentSlide > 0) {
          this.slides[this.currentSlide - 1].scrollIntoView({ behavior: 'smooth' });
        }
      }
    });
  }
}

class PresentationTools {
  constructor() {
    this.storageKeyHtml = 'YOUR_HTML_KEY';
    this.storageKeyNotes = 'YOUR_NOTES_KEY';
    this.savedRange = null;
    this.loadState();
    this.initToolbar();
    this.initContextMenu();
    this.setupSelectionListener();
  }
  saveState() {
    const container = document.getElementById('slides-container');
    if (container) {
      const clone = container.cloneNode(true);
      clone.querySelectorAll('[contenteditable]').forEach((el) => el.removeAttribute('contenteditable'));
      localStorage.setItem(this.storageKeyHtml, clone.innerHTML);
    }
    const notes = Array.from(document.querySelectorAll('.sticky-note')).map((note) => ({
      x: note.style.left,
      y: note.style.top,
      text: note.querySelector('textarea').value,
    }));
    localStorage.setItem(this.storageKeyNotes, JSON.stringify(notes));
  }
  loadState() {
    const savedHtml = localStorage.getItem(this.storageKeyHtml);
    if (savedHtml) {
      const container = document.getElementById('slides-container');
      if (container) container.innerHTML = savedHtml;
    }
    const savedNotes = localStorage.getItem(this.storageKeyNotes);
    if (savedNotes) {
      try {
        const notes = JSON.parse(savedNotes);
        notes.forEach((n) => this.restoreStickyNote(n.x, n.y, n.text));
      } catch (e) {
        console.error('Failed to parse notes', e);
      }
    }
  }
  clearState() {
    localStorage.removeItem(this.storageKeyHtml);
    localStorage.removeItem(this.storageKeyNotes);
    location.reload();
  }
  initToolbar() {
    this.toolbar = document.createElement('div');
    this.toolbar.id = 'selection-toolbar';
    this.toolbar.innerHTML = `
      <button id="btn-highlight">🖍️ 高亮</button>
      <button id="btn-annotate">💬 批注</button>
    `;
    document.body.appendChild(this.toolbar);
    this.initDeleteToolbar();
    this.annotationInput = document.createElement('div');
    this.annotationInput.id = 'annotation-input-container';
    this.annotationInput.innerHTML = `
      <input type="text" id="annotation-text" placeholder="输入批注内容..." autocomplete="off">
      <div class="btn-group">
        <button id="btn-anno-cancel">取消</button>
        <button id="btn-anno-confirm" class="confirm">确定</button>
      </div>
    `;
    document.body.appendChild(this.annotationInput);
    document.getElementById('btn-highlight').addEventListener('click', () => this.applyHighlight('highlighted-text'));
    document.getElementById('btn-annotate').addEventListener('click', () => this.showAnnotationInput());
    document.getElementById('btn-anno-cancel').addEventListener('click', () => this.hideAnnotationInput());
    document.getElementById('btn-anno-confirm').addEventListener('click', () => {
      const note = document.getElementById('annotation-text').value.trim();
      if (note) this.applyHighlight('annotated-text', note);
      this.hideAnnotationInput();
    });
    document.getElementById('annotation-text').addEventListener('keydown', (e) => {
      if (e.key === 'Enter') document.getElementById('btn-anno-confirm').click();
      if (e.key === 'Escape') document.getElementById('btn-anno-cancel').click();
    });
  }
  initDeleteToolbar() {
    this.deleteToolbar = document.createElement('div');
    this.deleteToolbar.id = 'delete-toolbar';
    this.deleteToolbar.innerHTML = `<button id="btn-delete-mark">🗑️ 删除标记</button>`;
    document.body.appendChild(this.deleteToolbar);
    this.activeMark = null;
    document.getElementById('btn-delete-mark').addEventListener('click', () => {
      if (this.activeMark) {
        const parent = this.activeMark.parentNode;
        while (this.activeMark.firstChild) parent.insertBefore(this.activeMark.firstChild, this.activeMark);
        parent.removeChild(this.activeMark);
        this.saveState();
        this.hideDeleteToolbar();
      }
    });
    document.addEventListener('click', (e) => {
      const mark = e.target.closest('.highlighted-text, .annotated-text');
      if (mark && !document.body.classList.contains('edit-mode')) {
        this.activeMark = mark;
        const rect = mark.getBoundingClientRect();
        this.deleteToolbar.style.display = 'flex';
        this.deleteToolbar.style.top = `${rect.top - 45}px`;
        this.deleteToolbar.style.left = `${rect.left + rect.width / 2 - this.deleteToolbar.offsetWidth / 2}px`;
        this.deleteToolbar.offsetHeight;
        this.deleteToolbar.style.opacity = '1';
        this.deleteToolbar.style.transform = 'translateY(0)';
      } else if (!this.deleteToolbar.contains(e.target)) {
        this.hideDeleteToolbar();
      }
    });
  }
  hideDeleteToolbar() {
    this.deleteToolbar.style.opacity = '0';
    this.deleteToolbar.style.transform = 'translateY(-10px)';
    setTimeout(() => {
      if (this.deleteToolbar.style.opacity === '0') this.deleteToolbar.style.display = 'none';
    }, 200);
    this.activeMark = null;
  }
  showAnnotationInput() {
    const selection = window.getSelection();
    if (!selection.rangeCount) return;
    this.savedRange = selection.getRangeAt(0).cloneRange();
    const rect = this.savedRange.getBoundingClientRect();
    this.toolbar.style.display = 'none';
    this.annotationInput.style.display = 'flex';
    this.annotationInput.style.top = `${rect.bottom + 10}px`;
    this.annotationInput.style.left = `${rect.left}px`;
    this.annotationInput.offsetHeight;
    this.annotationInput.style.opacity = '1';
    this.annotationInput.style.transform = 'translateY(0)';
    const input = document.getElementById('annotation-text');
    input.value = '';
    input.focus();
  }
  hideAnnotationInput() {
    this.annotationInput.style.opacity = '0';
    this.annotationInput.style.transform = 'translateY(-10px)';
    setTimeout(() => {
      if (this.annotationInput.style.opacity === '0') this.annotationInput.style.display = 'none';
    }, 200);
  }
  initContextMenu() {
    this.contextMenu = document.createElement('div');
    this.contextMenu.id = 'custom-context-menu';
    this.contextMenu.innerHTML = `
      <div id="menu-add-note">📝 在此处添加便签</div>
      <div id="menu-clear-all" style="color: var(--highlight-red);">🧹 清除所有标记</div>
      <div id="menu-reset-all" style="color: #64748b; font-size: 0.85rem; border-top: 1px solid #e2e8f0; margin-top: 4px; padding-top: 8px;">🔄 恢复初始内容(清空缓存)</div>
    `;
    document.body.appendChild(this.contextMenu);
    this.rightClickPos = { x: 0, y: 0 };
    document.addEventListener('contextmenu', (e) => {
      e.preventDefault();
      this.rightClickPos = { x: e.pageX, y: e.pageY };
      this.contextMenu.style.display = 'block';
      let left = e.clientX;
      let top = e.clientY;
      if (left + 180 > window.innerWidth) left -= 180;
      if (top + 120 > window.innerHeight) top -= 120;
      this.contextMenu.style.left = `${left}px`;
      this.contextMenu.style.top = `${top}px`;
    });
    document.addEventListener('click', (e) => {
      if (!this.contextMenu.contains(e.target)) this.contextMenu.style.display = 'none';
    });
    document.getElementById('menu-add-note').addEventListener('click', () => {
      this.createStickyNote(this.rightClickPos.x, this.rightClickPos.y);
      this.contextMenu.style.display = 'none';
    });
    document.getElementById('menu-clear-all').addEventListener('click', () => {
      if (confirm('确定要清除本页所有高亮、批注和便签吗？')) {
        document.querySelectorAll('.highlighted-text, .annotated-text').forEach((el) => {
          const parent = el.parentNode;
          while (el.firstChild) parent.insertBefore(el.firstChild, el);
          parent.removeChild(el);
        });
        document.querySelectorAll('.sticky-note').forEach((el) => el.remove());
        this.saveState();
      }
      this.contextMenu.style.display = 'none';
    });
    document.getElementById('menu-reset-all').addEventListener('click', () => {
      if (confirm('警告：这将清除所有高亮、批注、便签以及您修改过的文本，恢复到最初状态。确定吗？')) {
        this.clearState();
      }
      this.contextMenu.style.display = 'none';
    });
  }
  positionToolbarAt(rect, toolbar, offsetY = -50) {
    toolbar.style.top = `${rect.top + offsetY}px`;
    toolbar.style.left = `${rect.left + rect.width / 2 - toolbar.offsetWidth / 2}px`;
  }
  setupSelectionListener() {
    this.activeSelectionRange = null;
    document.addEventListener('mouseup', (e) => {
      setTimeout(() => {
        const selection = window.getSelection();
        const hasSelection = selection.toString().trim().length > 0;
        if (
          this.toolbar.contains(e.target) ||
          this.annotationInput.contains(e.target) ||
          this.contextMenu.contains(e.target) ||
          this.deleteToolbar.contains(e.target)
        ) {
          return;
        }
        if (hasSelection) {
          const range = selection.getRangeAt(0);
          this.activeSelectionRange = range.cloneRange();
          const rect = range.getBoundingClientRect();
          this.toolbar.style.display = 'flex';
          this.positionToolbarAt(rect, this.toolbar, -50);
          this.toolbar.offsetHeight;
          this.toolbar.style.opacity = '1';
          this.toolbar.style.transform = 'translateY(0)';
          this.hideAnnotationInput();
        } else {
          this.activeSelectionRange = null;
          this.hideToolbar();
          this.hideAnnotationInput();
        }
      }, 10);
    });
    window.addEventListener(
      'scroll',
      () => {
        if (this.activeSelectionRange) {
          const rect = this.activeSelectionRange.getBoundingClientRect();
          if (rect.top < -100 || rect.bottom > window.innerHeight + 100) {
            this.hideToolbar();
            this.hideAnnotationInput();
          } else {
            if (this.toolbar.style.display === 'flex') this.positionToolbarAt(rect, this.toolbar, -50);
            if (this.annotationInput.style.display === 'flex') {
              this.annotationInput.style.top = `${rect.bottom + 10}px`;
              this.annotationInput.style.left = `${rect.left}px`;
            }
          }
        }
        if (this.activeMark) {
          const rect = this.activeMark.getBoundingClientRect();
          if (rect.top < -100 || rect.bottom > window.innerHeight + 100) {
            this.hideDeleteToolbar();
          } else if (this.deleteToolbar.style.display === 'flex') {
            this.positionToolbarAt(rect, this.deleteToolbar, -45);
          }
        }
        if (this.contextMenu) this.contextMenu.style.display = 'none';
      },
      { passive: true, capture: true }
    );
  }
  hideToolbar() {
    this.toolbar.style.opacity = '0';
    this.toolbar.style.transform = 'translateY(-10px)';
    setTimeout(() => {
      if (this.toolbar.style.opacity === '0') this.toolbar.style.display = 'none';
    }, 200);
  }
  applyHighlight(className, annotationText = '') {
    let range;
    if (this.savedRange && annotationText) {
      range = this.savedRange;
    } else {
      const selection = window.getSelection();
      if (!selection.rangeCount) return;
      range = selection.getRangeAt(0);
    }
    try {
      const span = document.createElement('span');
      span.className = className;
      if (annotationText) span.setAttribute('data-annotation', annotationText);
      range.surroundContents(span);
      this.saveState();
    } catch (err) {
      alert('⚠️ 跨段落选择无法直接高亮，请在单段文字内进行选择。');
    }
    window.getSelection().removeAllRanges();
    this.savedRange = null;
    this.hideToolbar();
  }
  restoreStickyNote(x, y, text) {
    const note = this.createStickyNoteElement(x, y);
    note.querySelector('textarea').value = text;
  }
  createStickyNote(x, y) {
    const note = this.createStickyNoteElement(x, y);
    setTimeout(() => note.querySelector('textarea').focus(), 100);
    this.saveState();
  }
  createStickyNoteElement(x, y) {
    const note = document.createElement('div');
    note.className = 'sticky-note';
    note.style.left = typeof x === 'number' ? `${x}px` : x;
    note.style.top = typeof y === 'number' ? `${y}px` : y;
    note.innerHTML = `
      <div class="sticky-note-header">
        <span class="sticky-note-close">✖</span>
      </div>
      <textarea placeholder="在此输入页面批注..."></textarea>
    `;
    document.body.appendChild(note);
    const textarea = note.querySelector('textarea');
    textarea.addEventListener('input', () => this.saveState());
    const header = note.querySelector('.sticky-note-header');
    let isDragging = false;
    let startX;
    let startY;
    let initialX;
    let initialY;
    header.addEventListener('mousedown', (e) => {
      isDragging = true;
      startX = e.clientX;
      startY = e.clientY;
      initialX = note.offsetLeft;
      initialY = note.offsetTop;
      document.querySelectorAll('.sticky-note').forEach((n) => (n.style.zIndex = '9998'));
      note.style.zIndex = '9999';
    });
    document.addEventListener('mousemove', (e) => {
      if (!isDragging) return;
      e.preventDefault();
      const dx = e.clientX - startX;
      const dy = e.clientY - startY;
      note.style.left = `${initialX + dx}px`;
      note.style.top = `${initialY + dy}px`;
    });
    document.addEventListener('mouseup', () => {
      if (isDragging) {
        isDragging = false;
        this.saveState();
      }
    });
    note.querySelector('.sticky-note-close').addEventListener('click', () => {
      note.remove();
      this.saveState();
    });
    return note;
  }
}

function initFullscreen() {
  const btn = document.getElementById('fullscreen-btn');
  if (!btn) return;
  btn.addEventListener('click', () => {
    if (!document.fullscreenElement) {
      document.documentElement.requestFullscreen().catch(() => {});
    } else {
      document.exitFullscreen();
    }
  });
  document.addEventListener('fullscreenchange', () => {
    btn.innerHTML = document.fullscreenElement ? '✕' : '⛶';
    btn.title = document.fullscreenElement ? '退出全屏' : '全屏演示';
  });
}

document.addEventListener('DOMContentLoaded', () => {
  window.presTools = new PresentationTools();
  window.slidePres = new SlidePresentation();
  initFullscreen();
});
```

## Pre-delivery checklist

### Content quality
- [ ] **Content density**: Every slide has ≥ 3 bullet points or ≥ 120 characters of body text. No near-empty slides. Each bullet is 1–3 sentences with concrete detail.
- [ ] **Emphasis**: Key terms, findings, and conclusions use `<strong>` and/or `<span class="highlight-red">`.
- [ ] **Fact-checking**: All numbers and claims are verified from the source paper. No hallucinated data or Impact Factors.

### Citations & links
- [ ] **Citation links**: Every in-text `<a class="citation">` has a valid external `href` (`https://doi.org/...` or Google Scholar search) with `target="_blank"`. Zero `#`-only links.
- [ ] **Citation tooltips**: Every `.citation` has a `data-ref` attribute with a full APA-style reference string.

### Structure & DOM
- [ ] Step 1–2 answers reflected in deck type and `:root` theme.
- [ ] All required DOM ids present (`#mode-toggle-btn`, `#fullscreen-btn`, `#progressBar`, `#navDots`, `#sidebar-trigger`, `#toc-sidebar`, `#slides-container`).
- [ ] Slides are `section.slide` with `div.slide-content`.
- [ ] `#fullscreen-btn` present with `⛶` icon and `initFullscreen()` JS.

### Deck-specific
- [ ] **汇报用**: three-line tables + significance stars + `.table-note`; at least one SVG model in `.model-svg-container`; `.citation` DOI links; "个人思考与启发" slide covering ≥ 2 angles from the guidance.
- [ ] **自己学习用**: `.overview-flow` slide; "一句大白话总结" slide with detailed content; `.concept` explanations; `.qa-box` × 3+; Caveat loaded; `.sketch-*` used generously (≥ 1 per content slide, variety of types); `.tag.handwritten` × 2–3+ across deck, upright (no rotation), does not overlap text.
- [ ] **Model accuracy**: SVG model diagrams faithfully reproduce the paper's structural relationships. Mediation, moderation, and path directions match the original. No over-simplification.
- [ ] **Data literacy (速读版)**: All statistical notations (β, p, R², etc.) are paired with plain-language explanations. `.stat-label` uses jargon-free sentences.

### Technical
- [ ] Unique `storageKeyHtml` / `storageKeyNotes` per HTML file. Generate the slug from the first 4 lowercase English words of the paper title, joined by underscores (e.g., `navigating_adaptive_cycles_destination`). For Chinese-only titles, use the pinyin initials of the first 4 characters (e.g., `zyzd_yj_xw_yj`). This prevents localStorage key collisions across papers.
- [ ] SVG `<marker id="...">` unique if multiple SVGs (e.g. `arrow2`).
- [ ] Hover tooltips (`.citation::after`, `.concept::after`, `.annotated-text::after`) have `white-space: normal` and bounded `max-width`.
- [ ] `.slide` has sufficient `padding-left` (≥ `clamp(5rem, 8vw, 8rem)`) to avoid nav dot overlap.
- [ ] Toolbar `position: fixed` with scroll-follow logic (`positionToolbarAt` + `activeSelectionRange` tracking) present in JS.

## Common mistakes (DO NOT repeat)

1. **Thin content**: Generating slides with only a title + one or two short sentences. Every slide must be information-rich with ≥ 3 detailed bullet points or ≥ 120 characters. Each bullet should be a complete thought (1–3 sentences), not a vague one-liner.
2. **Fake citations**: Using `href="#ref-xxx"` internal anchors instead of real external DOI/Scholar links.
3. **Missing "个人思考" slide**: Forgetting this mandatory slide in academic decks.
4. **Handwritten elements overlapping or tilting text**: `.sketch-arrow`, `.tag.handwritten` must be positioned to avoid obscuring body content. `.tag.handwritten` must NEVER be rotated/tilted — keep `transform: none` (upright text is more legible).
5. **Tooltip overflow**: Long `::after` tooltip text exceeding the viewport. Always use `white-space: normal` + `max-width`.
6. **Toolbar not following scroll**: Selection/annotation toolbars must use `position: fixed` and **reposition on scroll** to follow the selected content. Use `activeSelectionRange.getBoundingClientRect()` to track position; only hide when the selection scrolls out of viewport.
7. **Nav dot overlap**: Content must not collide with left-side navigation dots; ensure adequate `padding-left`.
8. **Model oversimplification**: Drawing a simple `A → B` arrow when the paper actually shows mediation (`A → M → B`) or moderation. Always faithfully reproduce the exact model structure.
9. **Unexplained statistics**: Showing `β=0.61***` in quick study without explaining what β or *** means. Always add plain-language interpretations for non-expert audiences.
10. **Translated author names**: Writing Chinese characters for author names from an English paper. **Always keep the original romanized name** exactly as in the paper (e.g., "Shanshan Dai", not the Chinese equivalent).
11. **`.qa-a`/`.qa-q` flex layout broken by `<strong>` tags**: Never use `display:flex; gap` for QA label+body rows. Use `position:relative; padding-left:2.4rem` with `::before` pseudo-element for "Q:"/"A:" badges. This prevents misalignment when bold text or wrapped lines trigger different heights in each flex child.
12. **Content overflow on data-table slides**: Never put a full table (5+ rows) AND a full row of stat cards on the same slide without applying the Slide overflow prevention rules (reduce font-size, use flex-start alignment, reduce section padding).
13. **Wrong citation format (narrative vs parenthetical)**: Writing `(Author, Year) 叙述...` when the author is the subject of the sentence. Use narrative `Author (Year) 叙述...` when the author performs the action; use parenthetical `...结果 (Author, Year).` only when the citation is supplementary.

## Reference implementations

Project MVPs (for human diff, not for runtime copy-paste): `paper_academic.html`, `paper_quick_study.html` in the workspace root.
