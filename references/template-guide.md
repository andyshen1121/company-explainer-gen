# Company Explainer — Template Guide

This reference defines the complete design system for the company explainer HTML page. Read this before writing any HTML.

## Design Philosophy

**Editorial magazine style.** The page should feel like reading a well-designed long-form article — not a dashboard, not a slide deck, not a data dump. Narrative flow matters more than data density. White space is generous. Typography carries the design.

**Target audience:** Someone smart but unfamiliar with the company. A friend who says "so what does this company actually do?"

## Typography System

Use Google Fonts. The three-font stack is essential to the aesthetic:

```
Serif (headings, pullquotes): 'Noto Serif SC' for Chinese, 'DM Serif Display' for English, Georgia fallback
Sans (body text, UI): 'Noto Sans SC' for Chinese, -apple-system fallback
Mono (numbers, data, labels): 'Space Mono', monospace
```

For English-only pages, replace Noto Serif/Sans SC with other distinctive serif/sans pairs. Avoid generic fonts (Inter, Roboto, Arial). Each page should feel unique — vary the font combination.

**Google Fonts import:**
```html
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;700;900&family=Noto+Sans+SC:wght@300;400;500;700&family=DM+Serif+Display&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
```

## Color System

Define CSS variables in `:root`. The default palette is warm/editorial:

```css
:root {
  --bg: #FAF8F4;          /* warm cream page background */
  --bg-card: #FFFFFF;      /* card surfaces */
  --bg-dark: #1A1A1A;      /* hero, verdict box */
  --bg-accent: #F0EDE6;    /* metric boxes, subtle highlights */
  --text: #1A1A1A;         /* primary text */
  --text-secondary: #6B6560; /* secondary text */
  --text-light: #9A958E;   /* hints, labels */
  --accent: #C4441A;       /* primary accent (section numbers, timeline dots) */
  --accent-light: #E8593C; /* lighter accent for hero text */
  --blue: #2B5EA7;         /* data color 1 */
  --teal: #1A7F5C;         /* data color 2 (positive/growth) */
  --gold: #B8860B;         /* data color 3 (caution/medium) */
  --border: rgba(0,0,0,0.08); /* subtle borders */
  --serif: 'Noto Serif SC', 'DM Serif Display', Georgia, serif;
  --sans: 'Noto Sans SC', -apple-system, sans-serif;
  --mono: 'Space Mono', monospace;
}
```

Adapt the accent color to the company's brand if appropriate (e.g., blue for a finance company, green for an ESG company), but keep the overall warm editorial feel.

## Page Structure

```
┌─────────────────────────────────────────┐
│  HERO (dark bg, company name, tagline,  │
│  3-4 key stats)                         │
├─────────────────────────────────────────┤
│  Section 01 — Founder Story             │
│  (narrative, timeline)                  │
├─────────────────────────────────────────┤
│  Section 02 — What They Do              │
│  (explanation, product cards)           │
├─────────────────────────────────────────┤
│  Section 03 — How They Make Money       │
│  (revenue chart, metric cards)          │
├─────────────────────────────────────────┤
│  Section 04 — Competitive Moat          │
│  (moat cards with strength badges)      │
├─────────────────────────────────────────┤
│  Section 05 — Outlook & Risks           │
│  (risk list, verdict box)              │
├─────────────────────────────────────────┤
│  FOOTER (data sources, disclaimer)      │
└─────────────────────────────────────────┘
```

## Component Library

### 1. Hero Section

Dark background with subtle gradient overlay. Contains: eyebrow label, company name (h1), tagline, 3-4 key stats.

```html
<header class="hero">
  <div class="hero-eyebrow">COMPANY DEEP DIVE</div>
  <h1>读懂 <span>{Company Name}</span></h1>
  <p class="hero-sub">{Compelling one-line tagline}<br>{Second line if needed}</p>
  <div class="hero-stats">
    <div>
      <div class="hero-stat-val">{Value}</div>
      <div class="hero-stat-label">{Label}</div>
    </div>
    <!-- repeat for 3-4 stats -->
  </div>
</header>
```

Key CSS:
- `background: var(--bg-dark)` with a `::before` pseudo-element for subtle radial gradient color blobs
- Stats separated by `border-top: 1px solid rgba(255,255,255,0.08)`
- The `<span>` in h1 uses `color: var(--accent-light)` for emphasis
- Stat values use `font-family: var(--mono)`, 28px, bold
- Stat labels: 12px, uppercase, letter-spacing: 1px, low opacity

### 2. Section Container

Each section uses numbered eyebrows and serif headings. Sections are separated by top borders.

```html
<section class="section">
  <div class="container">
    <span class="section-num">01</span>
    <h2>{Section Title}</h2>
    <p>{Body text...}</p>
  </div>
</section>
```

Key CSS:
- `.container`: `max-width: 720px; margin: 0 auto; padding: 0 24px;`
- `.section`: `padding: 72px 0;` with `border-top: 1px solid var(--border)` between sections
- `.section-num`: `font-family: var(--mono); font-size: 13px; color: var(--accent); letter-spacing: 2px;`
- `h2`: `font-family: var(--serif); font-size: 32px; font-weight: 700;`
- `h3`: `font-family: var(--serif); font-size: 22px; font-weight: 700; margin: 36px 0 16px;`

### 3. Timeline

For company history / founding story. Vertical line with dots.

```html
<div class="timeline">
  <div class="timeline-item">
    <div class="timeline-year">{Year}</div>
    <div class="timeline-text">{Event description}</div>
  </div>
  <!-- repeat -->
</div>
```

Key CSS:
- Left padding with a `::before` vertical line (1px, accent color, low opacity)
- Each item has a `::before` dot (7px circle, accent color, positioned on the line)
- Year: `font-family: var(--mono); font-size: 13px; color: var(--accent); font-weight: 700;`
- Text: `font-size: 15px; color: #444;`

### 4. Product/Feature Cards

2-column grid for products, features, or business segments.

```html
<div class="product-grid">
  <div class="product-card">
    <div class="product-icon" style="background:{color};">{emoji}</div>
    <h4>{Product Name}</h4>
    <p>{Short description}</p>
  </div>
  <!-- repeat -->
</div>
```

Key CSS:
- Grid: `grid-template-columns: 1fr 1fr; gap: 16px;` (falls to 1-column on mobile)
- Card: white bg, subtle border, `border-radius: 12px; padding: 24px;` with hover shadow
- Icon: 36px square, colored background, white text/emoji, `border-radius: 8px;`
- h4: serif, 18px; description: 14px, secondary color

### 5. Revenue/Data Visualization (Pure CSS)

No JavaScript charts. Use CSS bar charts for revenue breakdowns.

```html
<div class="revenue-visual">
  <div class="rev-header">
    <h4>{Title}</h4>
    <span>{Growth rate}</span>
  </div>
  <div class="rev-bars">
    <div class="rev-bar-wrap">
      <div class="rev-bar" style="height:{%};background:{color};">
        <div class="rev-bar-val">{$Value}</div>
      </div>
      <div class="rev-bar-label">{Label}</div>
    </div>
    <!-- repeat for each segment -->
  </div>
  <div class="rev-legend">
    <span class="{class}">{Legend label}</span>
  </div>
</div>
```

Key CSS:
- Container: white card with border and 12px radius
- `.rev-bars`: `display: flex; align-items: flex-end; height: 180px;` with bottom border
- Each bar: flex item, colored, `border-radius: 4px 4px 0 0;`
- Value label positioned absolutely above the bar
- Legend uses colored `::before` pseudo-elements (10px squares)

### 6. Metric Cards

For key numbers (growth rate, customer count, profit margin, etc.).

```html
<div class="metric-row">
  <div class="metric-box">
    <div class="metric-val" style="color:{color};">{Value}</div>
    <div class="metric-label">{Label}<br>{Sub-label}</div>
  </div>
  <!-- repeat 3-4 -->
</div>
```

Key CSS:
- Grid: `repeat(auto-fit, minmax(140px, 1fr))` with 12px gap
- Box: `background: var(--bg-accent); border-radius: 10px; padding: 18px; text-align: center;`
- Value: `font-family: var(--mono); font-size: 26px; font-weight: 700;`
- Label: `font-size: 12px; color: var(--text-secondary);`

### 7. Pullquote

For emphasis quotes or key statements within narrative sections.

```html
<div class="pullquote">
  {Quote text}
  <cite>——{Attribution}</cite>
</div>
```

Key CSS:
- `border-left: 3px solid var(--accent); padding: 20px 0 20px 28px;`
- `font-family: var(--serif); font-size: 20px; font-style: italic;`
- Citation: sans-serif, 13px, normal style, light color

### 8. Moat/Advantage Cards

For competitive advantages with strength indicators.

```html
<div class="moat-item">
  <h4>{Moat Name} <span class="moat-badge {strong|medium}">{STRONG|MEDIUM}</span></h4>
  <p>{Explanation}</p>
</div>
```

Key CSS:
- Card: white bg, subtle border, 12px radius, 24px padding
- Badge: `font-family: var(--mono); font-size: 10px; letter-spacing: 1px; text-transform: uppercase;`
  - `.strong`: green-tinted background + text
  - `.medium`: gold-tinted background + text

### 9. Risk List

For risk factors with severity indicators.

```html
<div class="risk-list">
  <div class="risk-item">
    <div class="risk-icon {high|med}">{⚠|⚡}</div>
    <div>
      <div class="risk-title">{Risk Name}</div>
      <div class="risk-desc">{Description}</div>
    </div>
  </div>
  <!-- repeat -->
</div>
```

Key CSS:
- Each item: `display: flex; gap: 16px;` with bottom border separator
- Icon: 32px square, colored background, centered emoji, `border-radius: 8px;`
  - `.high`: red-tinted (accent color)
  - `.med`: gold-tinted
- Title: `font-weight: 500; font-size: 15px;`
- Description: `font-size: 14px; color: var(--text-secondary);`

### 10. Verdict/Summary Box

Dark card for the final takeaway. Always at the end of the last section.

```html
<div class="verdict">
  <h3>{Summary Title}</h3>
  <p>{Summary paragraph with <strong>key emphasis</strong> in bold}</p>
</div>
```

Key CSS:
- `background: var(--bg-dark); color: #fff; border-radius: 16px; padding: 40px 36px;`
- h3: serif, 26px, white
- Paragraph: `color: rgba(255,255,255,0.7);` with `<strong>` in white

### 11. Footer

```html
<footer class="footer">
  <p>数据来源：{Sources} · 截至 {Date}</p>
  <p>本页面仅供研究参考，不构成任何投资建议。</p>
</footer>
```

Key CSS:
- `text-align: center; padding: 48px 24px; font-size: 12px; color: var(--text-light);`
- Includes disclaimer (important for financial content)

## Responsive Breakpoint

Add a `@media (max-width: 560px)` block that:
- Reduces hero padding and h1 font-size
- Stacks product-grid to single column
- Reduces section padding
- Adjusts metric-row to 2-column
- Reduces verdict padding

## Complete CSS Reference

The full CSS for all components above should be included in a single `<style>` block in the `<head>`. The PLTR page (the original reference implementation) contains the complete CSS — replicate those exact styles, adapting only colors and fonts as needed for different companies.

## Content Writing Guidelines

1. **Hero tagline**: Maximum 2 lines. Should be evocative, not descriptive. "从PayPal黑帮到AI军火商" is better than "一家数据分析公司".
2. **Founder section**: Tell it like a story. Include conflict, setbacks, turning points. Human details make companies memorable.
3. **Product explanation**: Use concrete scenarios ("imagine a military commander with satellite images, intercepts, and field reports scattered across different systems..."). Never assume the reader knows industry jargon.
4. **Revenue section**: Show the breakdown visually, then explain each segment in 1-2 paragraphs. Always include growth rate context.
5. **Moat section**: Use the Hamilton Helmer 7 Powers or Porter's Five Forces framework to identify moats, but explain them in plain language. Always note where the moat is weakening.
6. **Verdict**: Honest and balanced. Structure: "{Company} is a company that is {strength}. However, {caveat}. If you believe {thesis}, then {conclusion}."
7. **Footnotes/disclaimer**: Always include data sources and a "not investment advice" disclaimer for any company with public stock.
