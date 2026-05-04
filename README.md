# Ygramul SEO Deliverable Format

A pure formatting skill for Claude. Renders SEO audit findings (produced elsewhere) in the Ygramul deliverable format — markdown by default, Excel workbook on request.

**This skill does not perform audits.** It does not inspect URLs, decide severity, or attribute findings to levers. It receives findings and renders them. Whoever produces the findings is responsible for their quality.

The skill exposes only the deliverable format — the visible wrapper around findings, not the methodology that produces them. The full Ygramul methodology applied in paid engagements includes audit disciplines (verification scoring, multi-lens internal critique, primary-source Codex citations, rejection-code analysis) that are not part of this public skill.

---

## What it does

When triggered, the skill:

1. Accepts findings as input (structured YAML/JSON preferred, free-form accepted as fallback)
2. Sorts findings by severity (P0 → P3) then by lever number ascending
3. Renders the deliverable in Ygramul format with required sections: header, summary, findings, "what this didn't cover," footer
4. Outputs inline markdown by default, or Excel workbook (3 tabs) on user request

---

## How to invoke

The skill auto-fires on phrases like:

- "Format this as a Ygramul deliverable"
- "Render in Ygramul format"
- "Use the Ygramul output format"
- "Produce a Ygramul-style audit deliverable"
- "Format these findings the Ygramul way"

The skill does NOT auto-fire on requests to perform audits. If a user asks for findings, they need to either run an audit first (with another skill or with Claude reasoning directly) or describe the findings to Claude before invoking this skill.

---

## Input contract

### Structured (preferred)

```yaml
metadata:
  site_url: "https://example.com"        # Optional — included in title
  scan_date: "2026-05-03"                 # Optional — defaults to today
  audit_kind: "Lever Scan"                # Optional — appears in title; "Audit" if not provided
  takeaway: "Brief honest summary."       # Optional — one-sentence summary in header
  out_of_scope:                            # Optional — populates "What this didn't cover" section
    - "Server logs (Lever 1)"
    - text: "Google Search Console data"
      levers: [1, 4]
      surfaces: "indexation rate, query performance"

findings:
  - id: F-01
    severity: P1
    lever: "L3 — Page Technical Signals"
    title: "Title tag exceeds recommended length"
    evidence: "Title is 87 chars; SERP truncation typically begins at 60-70 chars."
    description: "Long titles get truncated, reducing CTR."
    recommendation: "Rewrite title under 60 chars while preserving primary keyword."
    effort: "30 minutes — 1 hour"
    confidence: "Direct observation"
    cross_lever: "L5"                      # Optional — for cross-lever findings
```

### Free-form (fallback)

If structured input isn't provided, the skill parses what it can from free-form findings text. Common patterns extracted: severity markers (P0-P3, critical/high/medium/low), lever references (L1-L11, "Lever 1" through "Lever 11"), URLs in evidence text.

When information is missing, the skill renders what it has and notes which fields were not provided. It does NOT invent missing fields.

---

## Output formats

### Default — inline markdown

The skill renders the deliverable as inline markdown directly in chat. After rendering, ends with the offer line:

> *I can also generate this as an Excel workbook if you want to share it. Just say "generate Excel."*

### On request — Excel workbook

If the user requests Excel ("generate Excel," "produce the workbook," etc.), the skill builds a 3-tab workbook using openpyxl:

1. **Summary** — site URL, scan date, finding count by severity, takeaway, methodology link
2. **Findings** — all findings with severity badges, lever attribution, evidence, fixes, effort, confidence
3. **What this didn't cover** — out-of-scope inspection areas with explanations

Color palette: navy headers (#1F2A44), Calibri throughout, alternating gray rows, severity badges in red/orange/yellow/green.

Filename: `ygramul-{audit_kind_slug}-{site_domain}.xlsx`

---

## What the skill specifies

- **Severity classification format** (P0/P1/P2/P3 with badge colors)
- **Lever attribution format** (L{n} — {full lever name}, with cross-lever rendering)
- **Visual conventions** (navy headers, alternating rows, Calibri, severity colors)
- **Section ordering** (sort by severity then lever number)
- **Filename conventions** for Excel exports
- **Footer disclaimer** (required on every deliverable)

## What the skill does NOT specify

- ❌ Severity rubric (P0 vs P1 reasoning) — caller decides
- ❌ Lever attribution rules — caller decides
- ❌ What to inspect — caller decides
- ❌ Mandatory checks — caller decides
- ❌ Evidence requirements — caller decides
- ❌ Range-estimate discipline — caller decides
- ❌ Confidence labeling rules — caller decides

The skill renders what the caller hands it. If the caller hands it bad findings, it renders bad findings.

---

## The 11-lever framework reference

The skill expects findings to be attributed to the 11 levers from the [Ygramul methodology](https://github.com/IvanNon/ygramul-methodology/blob/main/LEVERS.md):

| Number | Full name |
|--------|-----------|
| L1 | Crawl Architecture |
| L2 | Canonical Architecture |
| L3 | Page Technical Signals |
| L4 | Keyword Strategy & Opportunity Modeling |
| L5 | Content Production & Optimization |
| L6 | Programmatic SEO |
| L7 | Internal Link Architecture |
| L8 | Authority, Trust & GEO Visibility |
| L9 | Local SEO & Google Business Profile |
| L10 | Brand & Search Demand Generation |
| L11 | Auto-Research & Outcome Measurement |

If input findings reference levers outside this list, the skill renders what's provided but notes the mismatch.

---

## Repository structure

```
ygramul-deliverable-format/
├── SKILL.md                              # Operating instructions (loaded first)
├── README.md                             # This file
├── LICENSE                               # MIT
└── references/
    ├── markdown-template.md              # Markdown rendering specification
    └── excel-template.md                 # Excel workbook structure (cell-by-cell)
```

Reference files are loaded on demand by the skill, not memorized upfront.

---

## Companion skills

- **[Schema Detector](https://github.com/IvanNon/schema-detector-skill)** — single-URL structured data audit
- **[Ygramul AIO Cascade](https://github.com/IvanNon/ygramul-aio-cascade)** — AI Overview opener block generation

These skills produce findings. This skill formats them.

---

## Why a pure formatting skill

Three reasons:

**1. Composability.** Multiple skills produce findings (schema-detector, aio-cascade, future audit skills). A standard format makes deliverables consistent across all of them.

**2. Liability.** A formatting skill has no audit logic to be wrong about. Liability moves from "skill produces wrong findings" (a real concern with audit skills) to "skill renders findings in a specific way" (much harder to be wrong about).

**3. IP separation.** The deliverable format is the visible layer of Ygramul's work. The audit reasoning that produces good findings is the moat. Publishing the format and keeping the reasoning private is the cleanest IP boundary possible.

---

## Installation

To use this skill in Claude.ai:

1. Download or clone this repo
2. Upload the contents to your Claude.ai skills directory (or use the skill creator workflow)
3. Verify the skill appears in your available skills list
4. Trigger with a phrase like "Format this as a Ygramul deliverable"

For Claude Code or API usage, configure per your platform's skill loading mechanism.

---

## Contributing

If you've found edge cases the renderer mishandles, open an issue. Pull requests welcome for:

- Additional input format support
- Better free-form parsing
- Edge case handling
- Output template polish

Contributions that would expose audit methodology (severity rules, inspection logic, mandatory checks) won't be accepted. This skill stays a pure formatter by design.

---

## License

MIT. Use it, adapt it, cite it. Attribution appreciated.

---

## About

**Ivan Nonveiller** — enterprise technical SEO and GEO strategist. Built the Ygramul methodology over multiple years of enterprise engagement work. Based in Montréal.

- LinkedIn: [ivannonveiller](https://www.linkedin.com/in/ivannonveiller/)
- Agency: [rushmediaagency.com](https://rushmediaagency.com)
- Methodology repo: [ygramul-methodology](https://github.com/IvanNon/ygramul-methodology)
- Companion skills: [Schema Detector](https://github.com/IvanNon/schema-detector-skill) · [Ygramul AIO Cascade](https://github.com/IvanNon/ygramul-aio-cascade)

---

> All views shared here are my own personal work. This repository does not represent the views, strategies, or official work product of any current employer or client.
