---
name: company-explainer-gen
description: "Generate a standalone, magazine-style HTML explainer page about a public company. The page is designed for readers who don't know the company well and want to understand its story, business model, revenue logic, competitive moat, and future outlook in one read. Trigger this skill whenever the user asks to 'make an HTML page about a company', 'generate a company deep dive page', 'create a company explainer', 'make a page like the PLTR one', or wants to produce a polished, standalone HTML document that explains a company to an unfamiliar audience. Also trigger when the user says things like '生成一个公司介绍页面', '做一个读懂XX的HTML', '帮我做一个公司分析页面'. This skill covers any publicly traded company. The output is always a single .html file with no external dependencies beyond Google Fonts."
---

# Company Explainer Page Generator

Generate a standalone, editorial-style HTML page that explains a public company to someone unfamiliar with it. The page reads like a magazine long-form article — engaging narrative combined with structured data visualization. One file, no server, opens in any browser.

## When to Use

- User wants an HTML page explaining a company's story, business model, and prospects
- User says "make a page like the PLTR/XX one" referencing a previous company explainer
- User wants to present a company analysis in a shareable, polished format
- User provides a company name/ticker and wants a reader-friendly deep dive

## Workflow: Research → Structure → Generate

### Phase 1: Research

Before writing any HTML, gather the information needed to tell the company's story. Use web search to collect:

1. **Founding story & people** — Who founded it, when, why, what's the origin story? Any famous connections (e.g., PayPal Mafia, Y Combinator)? Who is the current CEO and what's their background?
2. **What the company does** — Core products/services, who the customers are, what problem it solves. Aim for a "explain it to a smart friend over dinner" level of clarity.
3. **How it makes money** — Revenue model (subscription, ads, hardware, etc.), revenue breakdown by segment/geography, latest quarterly results, growth rate.
4. **Competitive moat** — What makes it hard to replace? Switching costs, network effects, brand, patents, regulatory barriers, scale advantages.
5. **Future outlook & risks** — Growth drivers, management guidance, TAM, and the top 3-5 risks that could break the thesis.

Search for the most recent earnings report and key financial metrics. Use the user's preferred language for the page content.

### Phase 2: Structure Content

Organize the research into **5 sections** (this is the canonical structure — adjust section titles to fit the company's story, but keep the logical flow):

```
01 — Founder Story / Origin
02 — What They Do (products, customers, core concept)
03 — How They Make Money (revenue model, breakdown, growth metrics)
04 — Competitive Moat (why it's hard to displace)
05 — Future Outlook & Risks (bull case, bear case, key risks)
```

**Content principles:**
- Write for a reader who has never heard of this company
- Lead with narrative (story, people, "why"), then layer in data
- Use analogies to make abstract business concepts concrete
- Keep each section focused — if it's getting long, cut the least essential parts
- End with a one-paragraph "verdict" that honestly summarizes: what kind of company is this, and what should a reader take away?

### Phase 3: Generate HTML

Read the template reference at `references/template-guide.md` before writing the HTML. It contains the complete design system, component library, and code patterns.

**Output rules:**
- Single `.html` file, saved to `/mnt/user-data/outputs/`
- All CSS inline in `<style>` — no external stylesheets except Google Fonts
- No JavaScript dependencies (Chart.js, D3, etc.) — all visualizations are pure CSS
- Responsive design (works on mobile and desktop)
- Language matches the user's language (Chinese, English, etc.)
- File name: `{ticker}-explainer.html` (e.g., `pltr-explainer.html`)

**After generating**, use `present_files` to share the HTML with the user.

## Customization

The user may request changes to the template:

- **Sections**: Add, remove, or reorder sections. Common additions: "Management Team", "Industry Context", "Valuation Analysis", "Investment Thesis".
- **Tone**: More casual/formal, more data-heavy/narrative-heavy.
- **Language**: The skill works in any language. Default to the user's conversation language.
- **Visual style**: The default is warm editorial (cream background, serif headings). Users may request dark mode, different color schemes, etc. — adapt the CSS variables accordingly.

If the user provides their own research or data, skip the research phase and go directly to structuring and generating.
