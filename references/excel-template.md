# Excel Template

The complete Excel workbook structure for Ygramul deliverable output. Generated using openpyxl when the user explicitly requests Excel ("generate Excel," "produce the workbook," etc.).

The workbook has three tabs: Summary, Findings, and What this didn't cover.

---

## Color palette and typography

```python
# Primary colors
NAVY = '1F2A44'           # Primary header background
NAVY_LIGHT = '3D5170'     # Secondary header background
WHITE = 'FFFFFF'
LIGHT_GRAY = 'F4F5F7'     # Alternating row background
MID_GRAY = 'DFE1E6'       # Borders
TEXT_DARK = '172B4D'      # Primary text on light backgrounds

# Severity badges
P0_BG = 'DE350B'          # Red — Critical
P0_FG = 'FFFFFF'
P1_BG = 'FF8B00'          # Orange — High
P1_FG = 'FFFFFF'
P2_BG = 'FFAB00'          # Yellow-orange — Medium
P2_FG = '172B4D'          # Dark text on yellow background for contrast
P3_BG = '00875A'          # Green — Low
P3_FG = 'FFFFFF'

# Typography
FONT_NAME = 'Calibri'
FONT_SIZE_TITLE = 16
FONT_SIZE_SECTION = 14
FONT_SIZE_HEADER = 11
FONT_SIZE_BODY = 11
FONT_SIZE_NOTE = 10
```

All sizes in points. Calibri is the canonical font.

---

## Tab 1 — Summary

| Row | Content | Style |
|-----|---------|-------|
| 1 | Title: `Ygramul {audit_kind} — {site_url}` | Merged A1:F1, NAVY bg, WHITE text, 16pt bold |
| 2 | Subtitle: `Rendered {scan_date}` | Merged A2:F2, italic, 10pt |
| 3 | (blank row) | |
| 4 | Section header: `Summary` | Merged A4:F4, NAVY bg, WHITE text, 14pt bold |
| 5 | (blank row) | |
| 6 | Total findings: `{N} findings detected across {lever_count} of 11 levers` | 11pt regular |
| 7 | (blank row) | |
| 8 | Severity table header: `Severity` \| `Count` | A8:B8, NAVY bg, WHITE text, 11pt bold |
| 9 | `P0 (Critical)` \| `{p0_count}` | A9 11pt regular; B9 P0_BG fill if count > 0 else regular, P0_FG text, bold, centered |
| 10 | `P1 (High)` \| `{p1_count}` | Same pattern with P1 colors |
| 11 | `P2 (Medium)` \| `{p2_count}` | Same pattern with P2 colors |
| 12 | `P3 (Low)` \| `{p3_count}` | Same pattern with P3 colors |
| 13 | (blank row) | |
| 14 | Section header: `Takeaway` (only if metadata.takeaway provided) | Merged A14:F14, NAVY bg, WHITE text, 14pt bold |
| 15 | Takeaway text (only if provided) | Merged A15:F15, 11pt regular, wrap |
| 16 | (blank row) | |
| 17 | Section header: `Methodology` | Merged A17:F17, NAVY bg, WHITE text, 14pt bold |
| 18 | `This is a Ygramul deliverable formatted from provided findings.` | 11pt regular |
| 19 | `See LEVERS.md for the full methodology.` | 11pt regular |
| 20 | Hyperlink: `https://github.com/IvanNon/ygramul-methodology/blob/main/LEVERS.md` | 11pt blue, underline |
| 21 | (blank row) | |
| 22 | Disclaimer (italic, gray): `Findings should be verified before acting.` | 10pt italic, color #6B7280 |

**Column widths:**
- A: 24
- B: 15
- C–F: 16

**Notes:**
- If `metadata.takeaway` is not provided, skip rows 14–16 entirely (don't leave blank section header)
- If `metadata.site_url` is not provided, title becomes just `Ygramul {audit_kind}` without the dash
- If audit_kind is not provided, title becomes `Ygramul Audit`

---

## Tab 2 — Findings

### Header row (row 1)

NAVY bg, WHITE text, 11pt bold, all columns:

| Column | Header | Width |
|--------|--------|-------|
| A | Finding ID | 12 |
| B | Severity | 14 |
| C | Lever | 38 |
| D | Title | 50 |
| E | Evidence | 60 |
| F | Description | 50 |
| G | Recommended fix | 50 |
| H | Effort | 18 |
| I | Confidence | 28 |

### Data rows (row 2 onward)

Each finding occupies one row. Field rendering:

| Cell | Content | Style |
|------|---------|-------|
| A{r} | Finding ID (e.g., `F-01`) | 11pt regular, centered |
| B{r} | Severity badge (e.g., `P0 (Critical)`) | 11pt bold, centered, background = severity color, foreground = severity FG color |
| C{r} | Lever attribution (full string from input, e.g., `L3 — Page Technical Signals`) | 11pt regular, wrap |
| D{r} | Finding title | 11pt bold, wrap |
| E{r} | Evidence | 11pt regular, wrap |
| F{r} | Description | 11pt regular, wrap |
| G{r} | Recommended fix | 11pt regular, wrap |
| H{r} | Effort estimate (or `not specified`) | 11pt regular, centered |
| I{r} | Confidence (or `not specified`) | 11pt regular, wrap |

**Alternating row fill:** even data rows (row 2, 4, 6, ...) get LIGHT_GRAY background fill on all columns except severity (which keeps its severity color). Odd data rows stay white.

**Borders:** thin gray (MID_GRAY) on all cell edges.

**Row height:** auto-fit, with minimum 60 points to allow text wrapping. Set `ws.row_dimensions[r].height = 60` as the floor.

**Vertical alignment:** top, for all wrapped cells.

**Sort order:** sort findings by severity (P0 → P1 → P2 → P3), then by lever number ascending. Renumber finding IDs after sorting (F-01 starts at top).

### Cross-lever rendering in column C

If a finding has `cross_lever`, render the Lever cell as:

```
L{primary} — {primary name} (crosses L{cross})
```

Example: `L8 — Authority, Trust & GEO Visibility (crosses L3)`

### Empty findings handling

If `findings` is empty, render row 2 as a single merged cell A2:I2 with content:

```
No findings provided. The skill formats findings; it does not generate them.
```

11pt italic, color #6B7280, centered.

---

## Tab 3 — What this didn't cover

### Header rows

| Row | Content | Style |
|-----|---------|-------|
| 1 | Title: `What this didn't cover` | Merged A1:B1, NAVY bg, WHITE text, 16pt bold |
| 2 | Subtitle: `Areas requiring additional data sources or full engagement work` | Merged A2:B2, italic, 10pt |
| 3 | (blank row) | |
| 4 | Section header: `Out-of-scope inspection targets` | Merged A4:B4, NAVY bg, WHITE text, 14pt bold |
| 5 | Header row: `Data source` \| `What it would surface` | A5:B5, NAVY_LIGHT bg, WHITE text, 11pt bold |

### Data rows (row 6 onward)

Each out-of-scope item gets one row.

If `metadata.out_of_scope` is provided as a list of strings:

```yaml
out_of_scope:
  - "Server logs (would surface crawl waste patterns — Lever 1)"
```

The renderer parses each string. If the string contains an em dash or " — ", split on that for the two columns. Otherwise put the whole string in column A.

If `metadata.out_of_scope` is provided as a list of objects:

```yaml
out_of_scope:
  - text: "Google Search Console data"
    levers: [1, 4]
    surfaces: "indexation rate, query performance, click-through rates"
```

The renderer uses:
- Column A: `text`
- Column B: `surfaces` + ` (Levers {levers_joined})`

If `metadata.out_of_scope` is NOT provided, use the default content (8 items, calibrated for Quick Scan / Lever Scan tier):

| Row | Column A | Column B |
|-----|----------|----------|
| 6 | Server logs | Crawl waste patterns, crawler frequency (Lever 1) |
| 7 | Google Search Console data | Indexation rate, query performance, click-through rates (Levers 1, 4) |
| 8 | Full sitewide crawl | Canonical drift, orphan pages, internal link patterns (Levers 2, 6, 7) |
| 9 | Backlink and authority data | Inbound link quality, anchor distribution, topical relevance (Lever 8) |
| 10 | AI-search citation sampling | AIO citation rates, Perplexity visibility, ChatGPT presence (Lever 8) |
| 11 | Keyword research data | Opportunity ranking, intent segmentation, roadmap (Lever 4) |
| 12 | Brand search trend data | Branded search growth, share of voice (Lever 10) |
| 13 | Cross-engagement learning | Every Ygramul engagement refines the framework's rules (Lever 11) |

Apply alternating row fill (LIGHT_GRAY on even rows). 11pt regular text. Top vertical alignment. Wrap enabled. Minimum row height 30pt.

### Tail section

After the data rows, append:

| Row | Content | Style |
|-----|---------|-------|
| (blank row) | | |
| Next | Section header: `Lever coverage` | Merged A:B, NAVY bg, WHITE text, 14pt bold |
| Next | `This deliverable touched {lever_count} of 11 levers.` | 11pt regular |
| Next | List of inspected levers (e.g., `Inspected: L1, L2, L3, L5, L8`) | 11pt regular |
| Next | List of not-inspected levers (e.g., `Not inspected: L4, L6, L7, L9, L10, L11`) | 11pt regular |
| (blank row) | | |
| Next | Section header: `Going deeper` | Merged A:B, NAVY bg, WHITE text, 14pt bold |
| Next | `A complete Ygramul engagement covers all 11 levers across multiple data sources.` | 11pt regular |
| Next | Hyperlink: `https://github.com/IvanNon/ygramul-methodology/blob/main/LEVERS.md` | 11pt blue, underline |
| Next | `Discuss a full engagement: [Calendly link]` (or omit if no Calendly configured) | 11pt regular |

### Empty out-of-scope handling

If `metadata.out_of_scope: []` or `metadata.out_of_scope: null` is explicitly provided (not just missing), skip Tab 3 entirely. A Full Audit deliverable doesn't need a "what we didn't cover" tab.

If `metadata.out_of_scope` is missing (not explicitly empty), use the default content above.

**Column widths for Tab 3:**
- A: 32
- B: 70

---

## Filename convention

Save the workbook with this pattern:

```
ygramul-{audit_kind_slug}-{site_domain}.xlsx
```

Where:
- `audit_kind_slug`: lowercase audit_kind with spaces replaced by hyphens (e.g., "Lever Scan" → "lever-scan", "Full Audit" → "full-audit")
- `site_domain`: domain extracted from site_url, with dots replaced by hyphens (e.g., "example.com" → "example-com")

Examples:
- `ygramul-lever-scan-example-com.xlsx`
- `ygramul-full-audit-mysite-org.xlsx`
- `ygramul-quick-scan-domain-net.xlsx`

If `audit_kind` not provided: use `audit` as slug.
If `site_url` not provided: use `deliverable-{date}` (e.g., `ygramul-audit-deliverable-2026-05-03.xlsx`).

Save to `/mnt/user-data/outputs/{filename}`. After saving, use `present_files` to share with the user.

---

## openpyxl build pattern

```python
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side
from openpyxl.utils import get_column_letter

# Color palette
NAVY = '1F2A44'
NAVY_LIGHT = '3D5170'
LIGHT_GRAY = 'F4F5F7'
MID_GRAY = 'DFE1E6'
P0_BG = 'DE350B'
P1_BG = 'FF8B00'
P2_BG = 'FFAB00'
P3_BG = '00875A'
FONT_NAME = 'Calibri'

# Style helpers
def header_font(size=11, color='FFFFFF', bold=True):
    return Font(name=FONT_NAME, size=size, color=color, bold=bold)

def navy_fill():
    return PatternFill('solid', fgColor=NAVY)

def severity_fill(severity):
    return PatternFill('solid', fgColor={
        'P0': P0_BG, 'P1': P1_BG, 'P2': P2_BG, 'P3': P3_BG
    }[severity])

def thin_border():
    side = Side(style='thin', color=MID_GRAY)
    return Border(left=side, right=side, top=side, bottom=side)

def wrap_alignment(horizontal='left'):
    return Alignment(wrap_text=True, vertical='top', horizontal=horizontal)

# Build workbook
wb = Workbook()

# === Tab 1: Summary ===
ws_summary = wb.active
ws_summary.title = "Summary"
# ... build per spec above ...

# === Tab 2: Findings ===
ws_findings = wb.create_sheet("Findings")
# ... build per spec above ...

# === Tab 3: What this didn't cover ===
ws_oos = wb.create_sheet("What this didn't cover")
# ... build per spec above ...

# Save
filename = f"ygramul-{audit_kind_slug}-{site_domain}.xlsx"
output_path = f"/mnt/user-data/outputs/{filename}"
wb.save(output_path)
```

---

## Visual reference — what a finished workbook looks like

Tab 1 (Summary): Navy title bar at top with site URL. Severity table with colored count cells visually showing where findings concentrate. Optional takeaway in its own section. Methodology footer with LEVERS.md link.

Tab 2 (Findings): Wide table with one row per finding. Severity column is the visual anchor — color-coded badges immediately show where the critical issues are. All other columns wrap text, making the table scannable but also detailed enough to act on directly.

Tab 3 (What this didn't cover): Two-column table of out-of-scope inspection areas with brief explanations of what each would surface. Followed by the "Lever coverage" summary and the "Going deeper" closing section.

The visual coherence across all three tabs (navy headers, alternating gray rows, severity color codes, Calibri throughout) is the signature of a Ygramul deliverable. The format is intentional and consistent.
