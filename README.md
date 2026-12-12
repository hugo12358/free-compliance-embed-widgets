# Free Zero-Tracking Compliance & Tax Micro-Widgets (MIT)

Six free, chromeless, **zero-tracking** (`no cookies`, `no analytics`, `no login`) interactive micro-widgets hosted on EU Frankfurt infrastructure (`kovatoolsstudio.com/embed/*`). Drop any widget into your blog, docs, or internal wiki with a single `<iframe>` tag.

### ▶ Watch the 37s Live Demo (Invoice PDF → Live-Formula Excel & EU VAT / XRechnung Audit)

[![Watch KovaTools Studio 37s Demo on YouTube](https://img.youtube.com/vi/iQrOHe85TG4/hqdefault.jpg)](https://www.youtube.com/watch?v=iQrOHe85TG4)

- **Test the Instant Invoice Sample (No Login)**: https://kovatoolsstudio.com/invoice-auditor?autorun=sample&utm_source=github&utm_medium=readme&utm_campaign=embed_widgets

---

## Live Widgets & One-Line Embed Snippets

### 1. WCAG 2.2 AA/AAA Contrast & Colour-Blindness Checker
- **Live Preview**: https://kovatoolsstudio.com/embed/contrast
- **Full Tool**: https://kovatoolsstudio.com/accessibility-auditor
```html
<iframe src="https://kovatoolsstudio.com/embed/contrast" width="100%" height="640" style="border:0;border-radius:12px;" loading="lazy" title="WCAG 2.2 Contrast Checker"></iframe>
```

### 2. EU & Japan E-Invoicing Deadlines (2025–2028) + VAT / T-Number Validator
- **Live Preview**: https://kovatoolsstudio.com/embed/einvoice-2027
- **Full Tool**: https://kovatoolsstudio.com/invoice-auditor
```html
<iframe src="https://kovatoolsstudio.com/embed/einvoice-2027" width="100%" height="720" style="border:0;border-radius:12px;" loading="lazy" title="EU and Japan E-Invoicing Deadlines"></iframe>
```

### 3. 2026 IRS Split Mileage Calculator (72.5¢ / 76¢) + $2,000 1099-NEC Check *(NEW in V14)*
- **Live Preview**: https://kovatoolsstudio.com/embed/us-mileage-2026
- **Full Tool**: https://kovatoolsstudio.com/advisory/us-tax-schedule-c
```html
<iframe src="https://kovatoolsstudio.com/embed/us-mileage-2026" width="100%" height="600" style="border:0;border-radius:12px;" loading="lazy" title="2026 IRS Mileage and 1099-NEC Calculator"></iframe>
```

### 4. Japan Reiwa 8 Qualified Invoice Transitional Credit Calculator (80%→70%→50%→30%→0%) *(NEW in V14)*
- **Live Preview**: https://kovatoolsstudio.com/embed/jp-reiwa8
- **Full Tool**: https://kovatoolsstudio.com/advisory/jp-tax-invoice-reiwa8
```html
<iframe src="https://kovatoolsstudio.com/embed/jp-reiwa8" width="100%" height="600" style="border:0;border-radius:12px;" loading="lazy" title="Japan Reiwa 8 Invoice Deduction Calculator"></iframe>
```

### 5. LLM Token & API Cost Comparator (GPT, Claude, Gemini, DeepSeek)
- **Live Preview**: https://kovatoolsstudio.com/embed/llm-cost
- **Full Tool**: https://kovatoolsstudio.com/calculators
```html
<iframe src="https://kovatoolsstudio.com/embed/llm-cost" width="100%" height="620" style="border:0;border-radius:12px;" loading="lazy" title="LLM API Cost Comparator"></iframe>
```

### 6. Mermaid Live Diagram-to-SVG Preview
- **Live Preview**: https://kovatoolsstudio.com/embed/mermaid
- **Full Tool**: https://kovatoolsstudio.com/diagram-studio
```html
<iframe src="https://kovatoolsstudio.com/embed/mermaid" width="100%" height="640" style="border:0;border-radius:12px;" loading="lazy" title="Mermaid Live SVG Preview"></iframe>
```

---

## Why Embed These Widgets?
- **Strict Zero Tracking**: No third-party cookies, no ad pixels, no sign-up walls.
- **Permissive Embedding**: Served with `Content-Security-Policy: frame-ancestors *` for clean iframe integration.
- **Deterministic Math**: Pure client-side / stateless calculations grounded in official 2026 statutes (IRS, NTA Japan, EU EN 16931, W3C WCAG 2.2).
- **License**: MIT — free for personal blogs, developer documentation, accounting portals, and educational sites.

Also see our **Stateless Remote MCP Server (12 tools, 11 keyless)**: https://github.com/hugo12358/kovatools-mcp-server
