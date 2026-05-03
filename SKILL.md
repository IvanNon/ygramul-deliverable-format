---
name: ygramul-deliverable-format
description: "Use this skill to render SEO audit findings in the Ygramul deliverable format. Trigger on phrases like: format this as a Ygramul deliverable, render in Ygramul format, use the Ygramul output format, produce a Ygramul-style audit deliverable, format these findings the Ygramul way, output in Ygramul style, Ygramul deliverable, Ygramul format. Also trigger when a user provides audit findings and asks for them to be packaged in 'the Rush Media format' or 'the standard SEO audit format'. Do NOT use this skill to perform an audit — it does not inspect URLs, classify severity, or attribute levers. It only renders findings produced elsewhere. For audit work, use a dedicated audit skill or have Claude reason through the findings first, then invoke this skill to format them."
---

# Ygramul Deliverable Format

A pure formatting skill. Renders SEO audit findings (produced elsewhere) in the Ygramul deliverable format — markdown by default, Excel workbook on request.

**This skill does not perform audits.** It does not inspect URLs, decide severity, or attribute findings to levers. It receives findings and renders them. Whoever or whatever produces the findings is responsible for their quality.

**About this skill:** The Ygramul methodology applied in paid engagements includes audit disciplines (verification scoring, multi-lens internal critique, primary-source Codex citations, rejection-code analysis) that determine *what* makes a good finding. This skill exposes only the deliverable format — the visible wrapper around findings, not the methodology that produces them. The 11-lever framework that anchors both is documented at [LEVERS.md](https://github.com/IvanNon/ygramul-methodology/blob/main/LEVERS.md).

**Companion skills:** [`schema-detector`](https://github.com/IvanNon/schema-detector-skill) (single-URL structured data audit), [`ygramul-aio-cascade`](https://github.com/IvanNon/ygramul-aio-cascade) (AIO opener generation).

---

## 1. What this skill does

Given a set of audit findings, this skill produces:

1. **Inline markdown report** (default) — header, summary, findings, "what this didn't cover"
2. **Excel workbook** (on request) — 3-tab workbook with the same content, color-coded by severity

The skill specifies:
- Field schema for findings (what fields each finding has)
- Severity classification format (P0/P1/P2/P3 with badge colors)
- Lever attribution format (L1–L11 with full lever names)
- Visual conventions (navy headers, alternating rows, Calibri font)
- Section ordering (sort by severity then lever number)
- Filename conventions for Excel exports

The skill does NOT specify:
- How severity should be classified (caller decides)
- How findings should be attributed to levers (caller decides)
- What evidence is required (caller decides)
- How effort estimates should be made (caller decides)
- Whether confidence labels are required (caller decides)

---

## 2. Input contract

The skill accepts findings in two forms. Structured input is preferred; free-form input is accepted as a fallback.

### 2.1 Structured input (preferred)

A list of findings, each with these fields:

```yaml
- id: F-01                          # Required. Sequential identifier.
  severity: P1                      # Required. One of: P0, P1, P2, P3.
  lever: "L3 — Page Technical Signals"  # Required. Lever number + full name.
  title: "Title tag exceeds recommended length"  # Required. Max 80 chars.
  evidence: "Title is 87 chars; SERP truncation typically begins at 60-70 chars."  # Required. Specific observation.
  description: "Long titles get truncated in search results, reducing CTR."  # Required. 1-2 sentences.
  recommendation: "Rewrite title under 60 chars while preserving primary keyword and brand."  # Required. Action-oriented.
  effort: "30 minutes — 1 hour"     # Optional. Range estimate.
  confidence: "Direct observation"  # Optional. "Direct observation" or "Inferred — verify before acting".
  cross_lever: "L5"                 # Optional. If finding crosses levers.
```

### 2.2 Free-form input (fallback)

If structured input isn't provided, the skill accepts free-form findings text and parses what's available. Common patterns it can extract:

- Severity markers (P0, P1, P2, P3, or critical/high/medium/low)
- Lever references (L1-L11, or "Lever 1" through "Lever 11")
- URLs in evidence text
- Numeric estimates (treated as effort if context suggests)

When information is missing from free-form input, the skill renders what it has and notes which fields were not provided. It does NOT invent missing fields.

### 2.3 Optional metadata

In addition to findings, the skill accepts optional metadata to populate the report header:

```yaml
site_url: "https://example.com"     # Optional. Subject of the audit.
scan_date: "2026-05-03"             # Optional. Defaults to today.
audit_kind: "Lever Scan"            # Optional. Defaults to "Audit". Examples: "Lever Scan", "Quick Scan", "Mini Audit", "Full Audit".
takeaway: "Brief honest summary."   # Optional. One-sentence summary for the header.
out_of_scope: ["Server logs", ...]  # Optional. List of inspection areas not covered.
```

If metadata is not provided, the skill uses sensible defaults or omits the corresponding section.

---

## 3. Output formats

### 3.1 Default — inline markdown

Render the findings as inline markdown using the template in `references/markdown-template.md`. This is the default behavior. The user receives the report directly in chat, no file generated.

After rendering markdown, end with this offer line:

> *I can also generate this as an Excel workbook if you want to share it. Just say "generate Excel."*

### 3.2 On request — Excel workbook

If the user requests Excel ("generate Excel," "produce the workbook," "make a spreadsheet," etc.), generate a 3-tab workbook using openpyxl per the specification in `references/excel-template.md`.

Save with filename pattern: `ygramul-{audit_kind_slug}-{site_domain}.xlsx` (e.g., `ygramul-lever-scan-example-com.xlsx`). If `audit_kind` or `site_url` not provided, use `ygramul-deliverable-{date}.xlsx`.

After saving, use `present_files` to share the workbook with the user.

---

## 4. Field rendering rules

### 4.1 Severity badges

Severity is rendered with these color codes:

| Severity | Background | Foreground | Label format |
|----------|-----------|------------|--------------|
| **P0** | `#DE350B` (red) | `#FFFFFF` (white) | "P0 (Critical)" |
| **P1** | `#FF8B00` (orange) | `#FFFFFF` (white) | "P1 (High)" |
| **P2** | `#FFAB00` (yellow-orange) | `#172B4D` (dark) | "P2 (Medium)" |
| **P3** | `#00875A` (green) | `#FFFFFF` (white) | "P3 (Low)" |

In markdown, severity is rendered as plain text (no color, since markdown doesn't support inline cell coloring): `**P0 — Critical**` or `**P1 — High**`.

In Excel, severity is rendered as a colored cell with the corresponding background and foreground.

### 4.2 Lever attribution

Always render the lever as `L{n} — {full lever name}`. Never render just `L{n}` or just the number.

The 11 levers and their canonical names:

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

If the input provides a finding with a lever attribution that doesn't match any of these (e.g., "L12" or a different naming), the skill notes the mismatch in the rendered output but renders what was provided. The skill does not silently correct or reject lever attributions.

### 4.3 Cross-lever findings

If a finding has a `cross_lever` field, render the lever line as:

```
Lever: L{primary} — {primary name} (crosses L{cross})
```

Example: `Lever: L8 — Authority, Trust & GEO Visibility (crosses L3)`

### 4.4 Evidence and recommendations

Both render as 1–2 sentences in the markdown body. In Excel, both go in their own columns with text wrapping enabled.

Evidence should be specific (a data point or observation). Recommendations should be action-oriented. The skill does NOT enforce these properties — it renders what's provided.

### 4.5 Effort estimates

Effort is rendered as text in the format provided. The skill does NOT enforce range vs. point estimates — that's the caller's discipline.

If effort is missing, render as `Effort: not specified`. Do NOT invent an estimate.

### 4.6 Confidence labels

Confidence renders as one of:
- `Confidence: Direct observation`
- `Confidence: Inferred — verify before acting`
- `Confidence: not specified` (if not provided)

The skill does NOT validate confidence labels. If the input provides a different confidence string, render it verbatim.

---

## 5. Section ordering

Findings are sorted in this order:

1. By severity: P0 → P1 → P2 → P3
2. Within same severity, by lever number ascending: L1 first, L11 last
3. Within same severity and lever, preserve input order

This ordering means critical issues surface first, and architectural foundation issues (L1/L2) precede execution issues within the same severity tier.

If the input findings are not in this order, the skill re-sorts them. The skill renumbers finding IDs after sorting (F-01, F-02, ...) unless the input explicitly requested ID preservation.

---

## 6. Output structure

### 6.1 Header

The header always contains:
- Title: `Ygramul {audit_kind} — {site_url}` (defaults to "Ygramul Audit" if metadata missing)
- Subtitle: `Rendered {scan_date}` (defaults to today)

### 6.2 Summary section

Contains:
- Total finding count: `{N} findings detected across {lever_count} of 11 levers`
- Severity table: count of P0/P1/P2/P3
- Optional one-sentence takeaway (if provided in metadata)

If `audit_kind` indicates a free-tier scan (Lever Scan, Quick Scan), and no P0 findings detected, the summary includes:

> *No P0 issues detected from public data. The findings below are P1/P2/P3 — opportunities and improvements rather than blockers.*

### 6.3 Findings section

Each finding renders with the field schema from §4. Finding IDs are sequential (F-01, F-02, ...). Findings sorted per §5.

If the findings list is empty, render:

> *No findings provided. The skill formats findings; it does not generate them.*

### 6.4 What this didn't cover (optional)

If `out_of_scope` metadata is provided, render this section using the template in `references/markdown-template.md`. The default fallback content (used when no `out_of_scope` is provided) lists common areas not covered by Quick Scan-tier audits.

This section is the conversion mechanism. It makes the gap between the current scan and a full engagement self-evident. Do NOT add hard CTAs, urgency triggers, or email capture. The closing line is a soft pointer to LEVERS.md and an optional Calendly link.

### 6.5 Footer disclaimer

Every output ends with:

> *This deliverable demonstrates the Ygramul methodology format. Findings should be verified before acting. The full methodology applied in paid engagements includes additional disciplines not visible in this output.*

This disclaimer is required, not optional. It anchors the IP boundary visibly in every deliverable.

---

## 7. Visual conventions (Excel)

The Excel workbook uses these colors and typography:

```
NAVY = '#1F2A44'           # Primary header background
NAVY_LIGHT = '#3D5170'     # Secondary header background
WHITE = '#FFFFFF'
LIGHT_GRAY = '#F4F5F7'     # Alternating row background
MID_GRAY = '#DFE1E6'       # Borders
TEXT_DARK = '#172B4D'      # Primary text on light backgrounds

# Severity badges
P0_BG = '#DE350B'  P0_FG = '#FFFFFF'
P1_BG = '#FF8B00'  P1_FG = '#FFFFFF'
P2_BG = '#FFAB00'  P2_FG = '#172B4D'
P3_BG = '#00875A'  P3_FG = '#FFFFFF'

FONT_NAME = 'Calibri'
```

Layout principles:
- Navy bg headers, white bold text, 14pt section / 11pt column
- Alternating row fills for readability
- Severity column rendered as colored cell with badge text
- Text wrapping enabled on description, evidence, recommendation columns
- Borders thin gray on all data cells
- Column widths sized for typical content (see `references/excel-template.md`)

The visual specification is intentional. It's the visible signature of a Ygramul deliverable.

---

## 8. Failure modes and how to handle them

| Situation | Handling |
|-----------|----------|
| Input findings empty | Render the report shell with "No findings provided" message in the Findings section |
| Required fields missing on a finding | Render the finding with `not specified` for missing fields. Do NOT invent missing fields |
| Severity value not recognized (e.g., "Critical" instead of "P0") | Map common variants: critical→P0, high→P1, medium→P2, low→P3. If no match, render as P3 with a note |
| Lever attribution doesn't match L1-L11 | Render as provided. Note the mismatch in the rendered output |
| User asks for the skill to perform an audit | Politely clarify: "I format findings, I don't produce them. Run an audit first (or describe findings to me), then I'll format the output." |
| User asks for severity recommendation | Decline. The skill formats; it doesn't classify |
| User provides findings about something other than SEO | Render anyway. The skill is format-agnostic on subject matter, though the format is calibrated for SEO/GEO work |
| User asks for verification status emojis or multi-lens critique | These are part of paid Ygramul engagements only. Politely point to LEVERS.md for the public methodology |

---

## 9. Reference files

These files contain the rendering templates. Read them when generating output.

- `references/markdown-template.md` — Markdown report template with all sections and conditional logic
- `references/excel-template.md` — Excel workbook structure with cell-by-cell specification

These are loaded on demand. Don't memorize them — reference them when rendering.

---

## 10. What this skill is NOT

- **NOT an audit tool.** It renders findings produced elsewhere
- **NOT a methodology prescription.** It does not specify how findings should be produced or classified
- **NOT a quality validator.** It renders bad findings as bad findings; it does not improve them
- **NOT a replacement for senior judgment.** It's a deliverable wrapper, nothing more
- **NOT exposing the full Ygramul engagement methodology.** Verification scoring, multi-lens critique, rejection codes, and Codex citations are paid-engagement only and are not part of this skill

If the user asks for any of the above, redirect honestly. The skill stays in its lane.
