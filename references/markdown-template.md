# Markdown Template

The complete markdown structure for rendering Ygramul deliverable output. The skill uses this template to render findings inline. All placeholders in `{curly braces}` are replaced with actual values from the input.

---

## Full template

```markdown
# Ygramul {audit_kind} — {site_url}

*Rendered {scan_date}*

## Summary

{N} findings across {lever_count} of 11 levers.

| Severity | Count |
|----------|-------|
| P0 (Critical) | {p0_count} |
| P1 (High) | {p1_count} |
| P2 (Medium) | {p2_count} |
| P3 (Low) | {p3_count} |

{takeaway_sentence_if_provided}

{conditional_no_p0_message_if_applicable}

---

## Findings

### F-01 — {severity_label} — {lever_attribution}

**{finding_title}**

**What I observed:** {evidence}

**Why it matters:** {description}

**Recommended fix:** {recommendation}

**Effort:** {effort_or_not_specified}

**Confidence:** {confidence_or_not_specified}

---

### F-02 — {severity_label} — {lever_attribution}

[...repeat for each finding...]

---

## What this didn't cover

{out_of_scope_section_if_provided_or_default}

---

*This deliverable demonstrates the Ygramul methodology format. Findings should be verified before acting. The full methodology applied in paid engagements includes additional disciplines not visible in this output.*

---

I can also generate this as an Excel workbook if you want to share it. Just say "generate Excel."
```

---

## Placeholder reference

### Header placeholders

| Placeholder | Source | Default if missing |
|-------------|--------|---------------------|
| `{audit_kind}` | metadata.audit_kind | "Audit" |
| `{site_url}` | metadata.site_url | omit the "— {site_url}" suffix entirely |
| `{scan_date}` | metadata.scan_date | today's date in `YYYY-MM-DD` format |

### Summary placeholders

| Placeholder | Source | Calculation |
|-------------|--------|-------------|
| `{N}` | findings | count of findings |
| `{lever_count}` | findings | count of distinct levers across findings |
| `{p0_count}` | findings | count where severity = P0 |
| `{p1_count}` | findings | count where severity = P1 |
| `{p2_count}` | findings | count where severity = P2 |
| `{p3_count}` | findings | count where severity = P3 |
| `{takeaway_sentence_if_provided}` | metadata.takeaway | render as `> {takeaway_sentence}` blockquote, or omit if not provided |

### Conditional `{conditional_no_p0_message_if_applicable}`

If `audit_kind` matches `["Lever Scan", "Quick Scan", "Mini Audit"]` AND `p0_count == 0` AND `total_findings > 0`, render:

```markdown
> *No P0 issues detected. The findings below are P1/P2/P3 — opportunities and improvements rather than blockers.*
```

If `total_findings == 0`, render the alternative summary in §"Empty findings handling" below.

### Finding placeholders

| Placeholder | Source | Format |
|-------------|--------|--------|
| `{severity_label}` | finding.severity | `P0 — Critical` / `P1 — High` / `P2 — Medium` / `P3 — Low` |
| `{lever_attribution}` | finding.lever | as provided, e.g. `L3 — Page Technical Signals` |
| `{finding_title}` | finding.title | as provided, max 80 chars |
| `{evidence}` | finding.evidence | as provided |
| `{description}` | finding.description | as provided |
| `{recommendation}` | finding.recommendation | as provided |
| `{effort_or_not_specified}` | finding.effort | as provided, or `not specified` |
| `{confidence_or_not_specified}` | finding.confidence | as provided, or `not specified` |

### Cross-lever rendering

If `finding.cross_lever` is provided, the lever attribution becomes:

```
{primary_lever_attribution} (crosses L{cross_lever})
```

Example: `L8 — Authority, Trust & GEO Visibility (crosses L3)`

---

## Empty findings handling

If `total_findings == 0`, replace the Findings section entirely with:

```markdown
## Findings

*No findings provided. The skill formats findings; it does not generate them.*
```

If the audit kind suggests this is a "no findings" honest result (e.g., Lever Scan with audit_kind metadata indicating clean site), use this alternative phrasing instead:

```markdown
## Findings

The audit produced no findings of significance. This is a real result — it indicates the inspected surface is clean. A deeper engagement might surface additional opportunities, but nothing significant is visible at this scan tier.
```

The skill chooses between these two phrasings based on whether the input metadata explicitly indicates a clean-site result (e.g., metadata field `clean_site: true`). Default to the first (skill-doesn't-render-what-isn't-there) if the metadata doesn't clarify.

---

## "What this didn't cover" section

### When metadata.out_of_scope is provided

Render each item as a bullet. The metadata structure expects each out-of-scope item as either a string or an object:

```yaml
out_of_scope:
  - "Server logs (would surface crawl waste patterns — Lever 1)"
  - text: "Google Search Console data"
    levers: [1, 4]
    surfaces: "indexation rate, query performance, click-through rates"
```

The renderer handles both:

```markdown
## What this didn't cover

- Server logs (would surface crawl waste patterns — Lever 1)
- Google Search Console data — would surface indexation rate, query performance, click-through rates (Levers 1, 4)
```

After the bulleted list, append:

```markdown
A complete Ygramul engagement covers all 11 levers across multiple data sources. The framework is documented at [LEVERS.md](https://github.com/IvanNon/ygramul-methodology/blob/main/LEVERS.md).

To discuss what a full engagement would surface for {site_url}: [Calendly link]
```

If `site_url` not provided, omit the "for {site_url}" portion of the closing line.

### When metadata.out_of_scope is NOT provided

Use this default content (calibrated for Quick Scan / Lever Scan tier):

```markdown
## What this didn't cover

This deliverable reflects findings produced from limited inputs. The following lever areas typically require additional data sources or full engagement work:

- **Server logs** — would surface true crawl waste patterns and crawler frequency (Lever 1)
- **Google Search Console data** — would surface indexation rate, query performance, click-through rates, SERP feature presence (Levers 1, 4)
- **Full sitewide crawl** — would surface canonical drift across templates, orphan pages, internal link patterns (Levers 2, 6, 7)
- **Backlink and authority data** — would surface inbound link quality, anchor distribution, topical relevance (Lever 8)
- **AI-search citation sampling** — would surface AIO citation rates, Perplexity visibility, ChatGPT search presence (Lever 8)
- **Keyword research data** — would surface opportunity ranking, intent segmentation, roadmap (Lever 4)
- **Brand search trend data** — would surface branded search growth, share of voice (Lever 10)
- **Cross-engagement learning** — every Ygramul engagement contributes to refining the framework's rules (Lever 11)

A complete Ygramul engagement covers all 11 levers across multiple data sources. The framework is documented at [LEVERS.md](https://github.com/IvanNon/ygramul-methodology/blob/main/LEVERS.md).
```

### When metadata.out_of_scope is explicitly empty (e.g., a Full Audit deliverable)

If `out_of_scope: []` or `out_of_scope: null` is explicitly provided (not just missing), omit the section entirely. A Full Audit deliverable doesn't need a "what we didn't cover" section because the assumption is that everything in scope was covered.

---

## Severity label rendering

Always render severity in markdown as a bold inline label:

| Input value | Rendered |
|-------------|----------|
| `P0` | `**P0 — Critical**` |
| `P1` | `**P1 — High**` |
| `P2` | `**P2 — Medium**` |
| `P3` | `**P3 — Low**` |

If the input provides severity in a non-standard format (e.g., "critical" or "Critical"), map it before rendering:

| Common variant | Maps to |
|----------------|---------|
| critical, Critical, CRITICAL | P0 |
| high, High, HIGH | P1 |
| medium, Medium, MEDIUM, mid, Mid | P2 |
| low, Low, LOW, minor, Minor | P3 |

If no match, render the value as provided (preserve the input verbatim) but add a note:

```markdown
### F-01 — {severity_as_provided} — {lever_attribution}
```

The note about non-standard severity goes in a small italicized line below the finding's title.

---

## Closing footer

The closing footer is required on every deliverable, regardless of audit kind:

```markdown
---

*This deliverable demonstrates the Ygramul methodology format. Findings should be verified before acting. The full methodology applied in paid engagements includes additional disciplines not visible in this output.*

---

I can also generate this as an Excel workbook if you want to share it. Just say "generate Excel."
```

The two parts are separate:
- The italicized disclaimer is the IP boundary statement (always present)
- The Excel offer line appears only when markdown was rendered (omitted if Excel was generated directly)

If the audit_kind indicates a "Full Audit" tier, the Excel offer line can be replaced with:

```markdown
The Excel version of this deliverable is the canonical format for Full Audits. Say "generate Excel" if you'd like the workbook output.
```

---

## Sample output

Below is a complete sample render with all sections populated. This is what the skill produces when given full structured input.

```markdown
# Ygramul Lever Scan — example.com

*Rendered 2026-05-03*

## Summary

5 findings across 4 of 11 levers.

| Severity | Count |
|----------|-------|
| P0 (Critical) | 1 |
| P1 (High) | 2 |
| P2 (Medium) | 2 |
| P3 (Low) | 0 |

> *Site has solid technical foundation but a critical canonical issue requires immediate attention.*

---

## Findings

### F-01 — **P0 — Critical** — L2 — Canonical Architecture

**Canonical tag points to a 404 URL**

**What I observed:** Canonical tag in HTML head points to `/products/old-sku-2023`, which returns HTTP 404.

**Why it matters:** The page is signaling "this URL is the canonical version" while the canonical itself is unreachable. Search engines may de-index the source URL as a result.

**Recommended fix:** Either correct the canonical to point to an indexable URL, or restore indexability on the canonical target.

**Effort:** 1–4 hours

**Confidence:** Direct observation

---

### F-02 — **P1 — High** — L1 — Crawl Architecture

**robots.txt missing sitemap reference**

**What I observed:** robots.txt at /robots.txt does not contain a Sitemap directive.

**Why it matters:** Search engines discover sitemaps faster when referenced from robots.txt. Missing reference adds discovery latency.

**Recommended fix:** Add `Sitemap: https://example.com/sitemap.xml` directive to robots.txt.

**Effort:** 15 minutes — 1 hour

**Confidence:** Direct observation

---

[... additional findings ...]

---

## What this didn't cover

This deliverable reflects findings produced from limited inputs. The following lever areas typically require additional data sources or full engagement work:

- **Server logs** — would surface true crawl waste patterns and crawler frequency (Lever 1)
- **Google Search Console data** — would surface indexation rate, query performance, click-through rates, SERP feature presence (Levers 1, 4)
[... additional out-of-scope items ...]

A complete Ygramul engagement covers all 11 levers across multiple data sources. The framework is documented at [LEVERS.md](https://github.com/IvanNon/ygramul-methodology/blob/main/LEVERS.md).

---

*This deliverable demonstrates the Ygramul methodology format. Findings should be verified before acting. The full methodology applied in paid engagements includes additional disciplines not visible in this output.*

---

I can also generate this as an Excel workbook if you want to share it. Just say "generate Excel."
```
