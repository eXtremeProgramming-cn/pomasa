# Deliverable Typography Master

**Category**: Structure
**Necessity**: Recommended

## Problem

How do you make a long Chinese report actually readable and navigable when it reaches the reader?

Pandoc's default templates produce a PDF that is technically correct and typographically poor: body text at a default size with no line-spacing discipline, headings indistinguishable from body text, footnotes crushed at the page bottom or pushed to an endnote block, long URLs bursting the text block, and no PDF outline at all, so a 90-page document has an empty bookmark panel in Acrobat and the reader can only scroll.

The failure is not random. It comes from leaving typography to per-project configuration: each project passes its own handful of flags to a converter, nobody owns the visual specification, and no one checks the result. Quality drifts with every deliverable, and the drift is invisible to the agent that produced it, because "does it look right" is not a checkable criterion.

A second, harder constraint: the obvious cheap route, printing HTML to PDF with a headless browser, cannot place footnotes at the bottom of the page (CSS `float: footnote` is not implemented in Chrome). Any deliverable whose citations must sit at the page foot cannot use that pipeline at all.

## Context

This pattern applies when:

- A research or analysis MAS delivers long-form documents (literature review, country report, translated book, policy paper) as PDF
- The document must carry citations, tables and an outline, and readers will navigate it non-linearly
- The same system produces many deliverables over time (per country, per topic, per run), so typographic consistency across documents matters
- Output language is CJK and/or Latin, and font pairing is not obvious

It does not apply to slides, posters, or table-shaped reports.

## Forces

- **Automation vs Precision**: a one-line pandoc call is automatic and ugly; hand-tuned LaTeX is precise and unreproducible
- **Reuse vs Local Control**: a shared master gives consistency but constrains per-project aesthetics
- **Pipeline Choice vs Capability**: browser printing is easy and portable but cannot do page-foot footnotes; TeX can, at the cost of a toolchain and fonts
- **Invisible Failure**: every typographic defect (empty outline, overfull line, missing font face) is silent in the build log unless explicitly probed

## Solution

**Extract typography into a reusable master: a versioned repository holding the LaTeX preamble and the build script, fixing six things once. Projects pass only title, accent color and a footnote table; the master is deployed to a fixed path and invoked through a thin per-project wrapper. Pair the master with a whole-document verification pass that turns each silent defect into a probe.**

### Core Principles

1. **The master is code, not flags**
   - A preamble file plus a build script, versioned in its own repository, not a collection of `--variable` arguments scattered across projects
   - Typography decisions are made once, in the master, and inherited by every deliverable
   - Projects supply only what genuinely varies: title, accent color, footnote table, kicker line

2. **Six things fixed by the master**
   - Page geometry and type scale (A4, 3.1cm side margins, 12pt body, 1.5 line spacing, 2em first-line indent)
   - Font pairing: a serif Latin face for body, a serif CJK face for Chinese, a sans face for headings, **with Bold/Italic faces declared for every family** (a missing Bold face makes xelatex loop at 100% CPU without an error)
   - Title block and heading hierarchy: centered display title with adaptive size, accent-colored sans headings with a hairline rule
   - **Page-foot footnotes**: 9pt, hanging indent, hairline rule above; the citation apparatus belongs at the foot of the page, not at the end of the document
   - Tables: three-line longtable, accent-colored header, column widths allocated by content with a floor for short columns
   - **PDF outline (bookmarks)**: one entry per heading, nested to the section/subsection depth

3. **Starred headings must be given an anchor and an outline entry**
   - Unnumbered headings (`\section*`) do not enter the table of contents and therefore produce no PDF bookmark
   - Emit `\phantomsection` plus `\addcontentsline{toc}{<level>}{<plain-text title>}` for every heading
   - Do **not** wrap the title in `\texorpdfstring` inside `\addcontentsline`: the macro is written verbatim into the bookmark string and surfaces in Acrobat as `exorpdfstring一、第一章…`

4. **Footnotes carry the citation; the master must survive hundreds of them**
   - Long documents carry hundreds of footnotes. Two known pathological combinations must be avoided: `footmisc`'s `bottom` option, and overly long footnote text (full URLs). Both can drive xelatex into a silent 100%-CPU loop
   - Keep footnote text to the bibliographic core (author, title, venue, year, DOI); put URLs and local library paths in a document-level source list instead

5. **Deploy from one authoritative copy**
   - The master repository is the only editable copy; wherever the runtime looks for it (a skill directory, a shared assets path, a vendor directory) that copy is a deployment, never hand-edited
   - Deployment is a documented, repeatable command — not a manual copy — so that "which version am I running" is answerable; if the deployment target is itself distributed across machines, the distribution step is part of the documented procedure

6. **Per-project wrapper, not per-project flags**
   - A thin script in the project's `scripts/` fixes the project's accent color, footnote source, output naming and destination
   - The wrapper is the project's answer to "how do we export", so onboarding does not depend on tribal knowledge

## Consequences

### Benefits

- **Consistent deliverables**: every document from the system shares one typographic voice
- **Navigable PDFs**: readers get a working outline panel; long reports become usable without scrolling
- **Correct citation placement**: footnotes land at the foot of the page where the reader needs them
- **Silent defects become explicit**: the verification pass converts "looks fine" into six measurable probes
- **Knowledge accumulation**: pitfalls discovered in one project are fixed once, for all projects

### Liabilities

- **Toolchain dependency**: needs TeX Live (xelatex, xeCJK, booktabs, longtable, footmisc, bookmark) and specific fonts; not portable to a bare machine
- **Font availability**: the master declares macOS CJK fonts; other platforms need a font-mapping variant
- **Master maintenance**: changes to the preamble must be regression-tested against an existing deliverable
- **Two-copy deployment**: the authoritative/deployed split needs discipline; editing the deployed copy silently diverges

## Implementation Guidelines

### Repository layout

The master is its own repository; the MAS references it by path, never copies it.

```
typography-master/               # the master, versioned independently
├── README.md                    # design specification + pitfall list
├── assets/
│   ├── preamble-zh.tex          # Chinese master (xeCJK)
│   ├── preamble-en.tex          # English master
│   └── build_article.py         # parse → LaTeX → 2-pass xelatex → verify
└── examples/                    # one worked example per genre (see below)
```

```
<mas>/
├── scripts/
│   └── export_report_pdf.sh     # per-project wrapper: accent, footnotes, naming
├── references/methodology/
│   └── typography.md            # this project's chosen values, if it overrides any
└── _output/                     # deliverables
```

### Reference parameter set (worked example)

The values below are the set that produced a readable 90-page Chinese literature review and two 230–260-page Chinese country reports. They are a **starting point to copy, not a law**: adjust the measured items (column widths, accent color, footnote size) and keep the structural ones (indent discipline, outline generation, verification probes).

**Page and type scale**

| Item | Value |
|---|---|
| Paper | A4 (210 × 297 mm) |
| Margins | top/bottom 2.5cm, left/right 3.1cm |
| Body size / leading | 12pt / `\linespread{1.5}` |
| First-line indent | 2em, **applied to every paragraph including the first after a heading and the first of the document** |
| Paragraph skip | 0.3em |
| `\emergencystretch` | 1.5em |
| Text width | ≈ 14.8cm (A4 minus 2 × 3.1cm) |

**Font pairing**

| Role | Latin | CJK |
|---|---|---|
| Body | TeX Gyre Pagella (Palatino-like) | Songti SC, Bold = Songti SC Bold, Italic = Kaiti SC |
| Headings, kicker, page header | TeX Gyre Heros (Helvetica-like), `\sffamily` | PingFang SC, Bold = PingFang SC Semibold |
| Scale | `Scale=MatchLowercase` on the sans face | `CJKecglue = \hskip 0.15em plus 0.05em minus 0.05em` |

**Title block**

| Item | Value |
|---|---|
| Display title | 25pt bold sans, centered; drop to 23/21/19pt at 14/19/25 characters |
| Long titles | break after the colon (title: subtitle), 7pt gap |
| Author / kicker | 13pt / `\footnotesize`, gray |
| Rule under title | short thick accent rule (0.34 textwidth, 2.2pt) + long thin gray rule (0.62 textwidth, 0.5pt) |

**Headings**

| Level | Size | Color | Rule |
|---|---|---|---|
| `##` | 16/22pt bold sans | darkened accent | hairline 0.8pt gray, full width, 0.45em above |
| `###` | 13/18pt bold sans | accent | none |
| Spacing | `##` 1.8em above / 0.8em below; `###` 1.3em / 0.4em | | |

**Footnotes (page foot)**

| Item | Value |
|---|---|
| Size / leading | 9pt / 12.6pt |
| Indent | hanging 1.4em, `flushmargin`, `\raggedright\sloppy` |
| Rule above | 0.28 textwidth, 0.4pt, gray |
| Separation from body | `\skip\footins` 10pt ± 2pt |
| Split penalty | `\interfootnotelinepenalty` 200 (a very high value invites the silent loop) |
| Footnote text | bibliographic core only — author, title, venue, year, page, DOI; **no URLs** |

**Tables**

| Item | Value |
|---|---|
| Environment | `longtable` + `booktabs`, header repeats per page |
| Body size | `\footnotesize`; `\arraystretch` 1.16 |
| `\tabcolsep` | 4pt |
| Column width | `\dimexpr <fraction>\linewidth - 2\tabcolsep\relax`, fractions from content length, floor ≈ 4–10 CJK characters |
| Header | bold sans, darkened accent |
| Rules | `\toprule` / `\midrule` / `\bottomrule` only — no vertical rules |

**Reference entries (document-level source list)**

| Item | Value |
|---|---|
| Indent | hanging 2.6em |
| Size | 10.6pt / 14.2pt, `\raggedright\sloppy` |
| Separator | 0.32em between entries |
| Entry form | `[ID] Author. Title. Venue, Year, pages. DOI/URL. Local path.` |

**Outline (bookmarks)**

| Item | Value |
|---|---|
| Generation | `\phantomsection` + `\addcontentsline{toc}{<level>}{<plain title>}` before every starred heading |
| Package | `bookmark` |
| `\hypersetup` | `bookmarks=true, bookmarksnumbered=false, bookmarksopen=true, bookmarksopenlevel=2, pdfstartview=FitH` |
| Expected result | 69 entries for a 10-section / 60-subsection review; nesting depth 2 |

**Page header and footer**

| Item | Value |
|---|---|
| Header | left: running short title (footnotesize, gray); right: page number |
| First page | no header, page number in footer only |
| `\headsep` / `\footskip` | 14pt / 28pt |

**Colors (two worked schemes)**

| Role | Political/current-affairs | Institutional report |
|---|---|---|
| Accent | `8A1F1F` (deep red) | `4A6B8A` (muted blue) |
| Accent dark (headings) | derived from accent by darkening to ~55% (`8A1F1F` → `4B1111`) | derived (`4A6B8A` → `283A4B`) |
| Soft fill (boxes) | `EAF2F2` | — |
| Gray text | `5A6467` | — |
| Rule gray | `C9D6D8` | — |

**Verification thresholds**

| Probe | Threshold |
|---|---|
| Overfull `\hbox` | exactly 0 |
| Ink margins | left/right difference ≤ 2px at 100 dpi |
| Font embedding | every CJK face `emb yes` |
| Outline | entry count ≈ heading count; depth = heading depth |
| Page count | compare against the previous build; a jump needs an explanation |

### Invocation

```bash
python3 <master>/assets/build_article.py \
  --input final_report.md --lang zh \
  --title "…" --kicker "…" --headleft "…" \
  --accent 8A1F1F \
  --footnotes footnotes.json \
  --tex tmp/article.tex
```

`--footnotes` takes `{"1": "note text", "2": "..."}`; the body uses `[^1]` markers, which the builder expands into `\footnote{...}` at the marker position.

The wrapper in the MAS does three things beyond the master's defaults: pins the project accent color, points at the project's footnote table, and fixes the output name (`<title> [<timestamp>].pdf`) and destination.

### Input markdown dialect

Headings `#`/`##`/`###`; one paragraph per line; `> ` for block quotes; `YYYY年——…` for timeline entries; consecutive `|` rows for pipe tables; `- [SRC-001] …` lines for hanging-indent reference entries; `[^n]` for footnotes.

### Whole-document verification (non-negotiable)

Report nothing as done until all six probes pass:

| Probe | Command | Pass criterion |
|---|---|---|
| Page count and size | `pdfinfo` | expected count; A4 |
| Font embedding | `pdffonts` | every CJK face shows `emb yes` |
| Overfull lines | build log | `Overfull \hbox` count is 0 |
| Ink margins | render PNG, measure ink bounding box | left/right margin difference ≤ 2px; no ink touching the edge |
| **PDF outline** | read outline structure | entry count comparable to heading count; nesting depth matches heading depth |
| Last page | `pdftotext -f N -l N` | no stray content from source files after the document end |

The outline probe is the one most easily forgotten and most visible to the reader: a document with zero bookmarks looks finished and navigates badly.

### Known pitfalls (each one measured, each one fixed in the master)

1. `%` inside `\url{}` will comment out the closing brace of a `\footnote` argument — `\footnote`'s argument is read with normal catcodes, so `\url` cannot protect it. Use `\href{<escaped target>}{<escaped display>}` instead.
2. Long URLs in footnotes or reference entries have no break points and overflow the measure. Build the display string character by character, inserting `\allowbreak{}` every ten characters; post-hoc chunking of an escaped string cuts macros in half.
3. `footmisc` with the `bottom` option plus several hundred long footnotes sends xelatex into a silent infinite loop.
4. `\addcontentsline` with an empty title produces an empty bookmark; with `\texorpdfstring` it produces a garbled bookmark.
5. `indentfirst` handles the paragraph after a heading; the very first paragraph of the document is still unindented and needs `\hspace*{\parindent}` (`\indent` after `\end{center}` is ineffective).
6. Table column widths must subtract `tabcolsep`: write `\dimexpr <fraction>\linewidth - 2\tabcolsep\relax` per column and set `tabcolsep` to 4pt, otherwise the table overflows by exactly the padding.
7. **A template default for the "dark accent" will not follow a custom accent.** If the master defines `accentdark` as a fixed value (the default scheme's dark teal) and a project only overrides `accent`, the title block and section headings stay dark teal while the rules and links turn the project color — a mismatch that is only visible when someone looks at the rendered page. Derive `accentdark` from `accent` (multiply RGB by ~0.55) unless explicitly given.

## Related Patterns

- **[Pandoc-Ready Markdown Format](./STR-08-pandoc-ready-markdown.md)**: provides the input-side format discipline this pattern consumes
- **[Deliverable Export Pipeline](./STR-09-deliverable-export-pipeline.md)**: provides the output directory, script placement and timestamped naming; this pattern specifies what the PDF inside that pipeline must look like
- **[Composable Document Assembly](./STR-05-composable-document-assembly.md)**: assembles sections mechanically; the master consumes the assembled document
- **[Citation Discipline](./QUA-04-citation-discipline.md)**: decides what the footnotes say; this pattern decides where they sit and how they are set
- **[Verifiable Data Lineage](./QUA-03-verifiable-data-lineage.md)**: source numbering that footnote text must be able to resolve

## Checklist

When designing the system, confirm the following:

- [ ] Typography lives in a versioned master (preamble + build script), not in per-project converter flags
- [ ] Every heading emits `\phantomsection` + `\addcontentsline` with a plain-text title
- [ ] PDF outline verified: entry count and nesting depth read from the produced file, not assumed
- [ ] Page-foot footnotes enabled, with footnote text kept short enough to avoid the silent-loop pathologies
- [ ] Tables use column widths that subtract `tabcolsep`
- [ ] All CJK font families declare Bold (and Italic) faces
- [ ] The master has exactly one editable copy; the deployed copy is never hand-edited
- [ ] A thin per-project wrapper fixes accent color, footnote source and output naming
- [ ] The six whole-document probes run before any delivery is announced