# Free Zero-Tracking Compliance & Developer Embed Widgets

Drop-in, zero-tracking, no-login HTML `<iframe>` micro-widgets hosted in Frankfurt, EU (`Content-Security-Policy: frame-ancestors *`, zero cookies, zero ad trackers) by **[KovaTools Studio](https://kovatoolsstudio.com)**.

Use them freely in engineering blogs, compliance wikis, Notion/Confluence pages, documentation sites, and client portals.

---

## 1. WCAG 2.2 AA/AAA Contrast Ratio Checker
Deterministic relative-luminance contrast math (`4.5:1` AA normal text, `3:1` UI components, `7:1` AAA).

- **Live standalone widget**: https://kovatoolsstudio.com/embed/contrast
- **Full AccessAudit suite (HTML/ARIA/PDF-UA)**: https://kovatoolsstudio.com/accessibility-auditor

```html
<iframe
  src="https://kovatoolsstudio.com/embed/contrast"
  title="WCAG 2.2 Contrast Checker — KovaTools Studio"
  width="100%"
  height="460"
  style="border:1px solid #e2e8f0;border-radius:12px;"
  loading="lazy">
</iframe>
```

## 2. EU E-Invoicing 2026 / 2027 Mandate Deadline Checker
Interactive mandate timeline for Germany (`XRechnung` / `ZUGFeRD`), France (`Factur-X`), Belgium (`Peppol`), Poland (`KSeF`), and Japan (`Reiwa 8` Qualified Invoice).

- **Live standalone widget**: https://kovatoolsstudio.com/embed/einvoice-2027
- **Full StatementAudit suite (PDF → 2-Sheet Excel + VAT Check)**: https://kovatoolsstudio.com/invoice-auditor

```html
<iframe
  src="https://kovatoolsstudio.com/embed/einvoice-2027"
  title="EU E-Invoicing 2026/2027 Deadline Checker — KovaTools Studio"
  width="100%"
  height="480"
  style="border:1px solid #e2e8f0;border-radius:12px;"
  loading="lazy">
</iframe>
```

## 3. LLM Token & API Cost Calculator
Compare token costs across major LLM APIs & self-hosted GPU clusters instantly in the browser.

- **Live standalone widget**: https://kovatoolsstudio.com/embed/llm-cost
- **Full Tax, VAT & GPU/LLM Calculator suite**: https://kovatoolsstudio.com/calculators

```html
<iframe
  src="https://kovatoolsstudio.com/embed/llm-cost"
  title="LLM Token & API Cost Calculator — KovaTools Studio"
  width="100%"
  height="460"
  style="border:1px solid #e2e8f0;border-radius:12px;"
  loading="lazy">
</iframe>
```

## 4. Mermaid Diagram Live Preview Widget
Live responsive Mermaid diagram renderer with syntax validation and SVG export.

- **Live standalone widget**: https://kovatoolsstudio.com/embed/mermaid
- **Full FlowCanvas Diagram Studio (SVG / 2× PNG / Draw.io XML)**: https://kovatoolsstudio.com/diagram-studio

```html
<iframe
  src="https://kovatoolsstudio.com/embed/mermaid"
  title="Mermaid Diagram Preview — KovaTools Studio"
  width="100%"
  height="520"
  style="border:1px solid #e2e8f0;border-radius:12px;"
  loading="lazy">
</iframe>
```

---

## Also Open Source from KovaTools Studio
- **MCP Server (Remote HTTP `/api/mcp` + Local Stdio `npx`)**: https://github.com/hugo12358/kovatools-mcp-server
- **Multi-Language REST API Examples (cURL / Python / Node.js)**: https://github.com/hugo12358/kovatools-api-examples
- **All 20 Zero-Retention Suites**: https://kovatoolsstudio.com

## 5. US 2026 IRS Split-Year Mileage (72.5¢ / 76¢) & $2,000 1099-NEC Checker
Pure browser-local 2026 Schedule C mileage calculator (`72.5¢/mi` Jan–Jun 2026 IR-2025-128 vs `76¢/mi` Jul–Dec 2026 IR-2026-29) plus OBBBA `$2,000` Form 1099-NEC threshold check.

- **Live standalone widget**: https://kovatoolsstudio.com/embed/us-mileage-2026
- **Full 25ms Schedule C Advisory Pack (.xlsx + .docx)**: https://kovatoolsstudio.com/advisory/us-tax-schedule-c?autorun=sample

```html
<iframe
  src="https://kovatoolsstudio.com/embed/us-mileage-2026"
  title="US 2026 IRS Mileage & 1099-NEC Calculator — KovaTools Studio"
  width="100%"
  height="480"
  style="border:1px solid #e2e8f0;border-radius:12px;"
  loading="lazy">
</iframe>
```

## 6. Japan Reiwa 8 (Oct 2026) 80% → 70% Invoice Credit & NTA T-Number Checker
Browser-local NTA 13-digit mod-9 Qualified Invoice T-Number check-digit verifier + enacted Reiwa 8 (`2026-10-01`) `80% → 70%` transitional credit impact calculator.

- **Live standalone widget**: https://kovatoolsstudio.com/embed/jp-reiwa8
- **Full 25ms Japan Reiwa 8 Advisory Pack (.xlsx + .docx)**: https://kovatoolsstudio.com/advisory/jp-tax-invoice-reiwa8?autorun=sample

```html
<iframe
  src="https://kovatoolsstudio.com/embed/jp-reiwa8"
  title="Japan Reiwa 8 Invoice Credit & T-Number Checker — KovaTools Studio"
  width="100%"
  height="480"
  style="border:1px solid #e2e8f0;border-radius:12px;"
  loading="lazy">
</iframe>
```

---

- **14 Official-Statute Local-Law Advisory Packs (25ms deterministic)**: https://kovatoolsstudio.com/advisory
- **12-Tool Stateless Remote MCP Server (11 keyless)**: https://kovatoolsstudio.com/developers
- **7 Languages**: [EN](https://kovatoolsstudio.com) · [简体中文](https://kovatoolsstudio.com/lang/zh) · [日本語](https://kovatoolsstudio.com/lang/ja) · [Deutsch](https://kovatoolsstudio.com/lang/de) · [Español](https://kovatoolsstudio.com/lang/es) · [Français](https://kovatoolsstudio.com/lang/fr) · [Português](https://kovatoolsstudio.com/lang/pt-br)
