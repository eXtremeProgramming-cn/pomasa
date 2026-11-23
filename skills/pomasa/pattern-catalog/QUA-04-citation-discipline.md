# Citation Discipline

**Category**: Quality
**Necessity**: Recommended

## Problem

How many citations should a report carry, and what form should they take, so that the reader can trace a claim without the prose turning into an index?

Left to itself, an AI writing a literature review or a country report annotates everything. Every sentence that mentions a finding gets a parenthetical source id; every paragraph accumulates six, ten, twenty of them. The document becomes unreferenceable in the opposite direction from the one people worry about: not too few citations, but so many that no single one is doing work. The prose stops making assertions and starts enumerating.

Two failure modes follow, and they are usually present together:

- **Citations as prose.** The source id becomes a noun phrase: "SRC-034 argues that…", "SRC-521's survey shows…". The reader is handed an internal identifier where a subject belongs, and the fact is hedged into a report about a document rather than stated.
- **Citations as decoration.** A synthesis sentence, a judgment, a transition, a recap of something already evidenced three paragraphs earlier — all get a source id, because "citing" feels like rigor. The identifier points at a source that does not specifically support that sentence.

There is also a structural consequence: if the citation apparatus is a parenthetical id rather than a footnote or an endnote with a full bibliographic entry, a reader holding the PDF cannot get from the claim to the original at all. The document is traceable in principle, inside the repository, and untraceable in practice, outside it.

## Context

This pattern applies when:

- A MAS produces long-form documents whose claims must be sourced (literature reviews, research reports, policy papers)
- Sources are numbered and registered in a repository (see Verifiable Data Lineage)
- The deliverable is read as a document, not queried as a database — so the citation must resolve on the page

## Forces

- **Rigor vs Readability**: more citations read as more rigorous, up to the point where the prose stops being prose
- **Traceability vs Density**: every claim ideally resolves to a source; a document where every clause resolves is unreadable
- **Machine Lineage vs Human Citation**: stable source ids serve the repository; footnotes with bibliographic entries serve the reader
- **Uniformity vs Judgment**: a mechanical rule is checkable; deciding which sentences deserve a citation is editorial judgment

## Solution

**Cite at the level of the claim that needs tracing, in a form the reader can follow on the page. Adopt five checkable rules and measure the density.**

### The rules

1. **Cite only what needs tracing.** Attach a citation where the text states a specific fact that a reader might want to verify: a number, a named policy/statute/standard, a quoted clause, a direct quotation, a dated event. Do **not** cite synthesis sentences, judgments, evaluations, transitions, or recaps of already-cited facts.
2. **One citation per sentence, at most.** A sentence carrying three or more source ids is doing index work, not argument. Split the sentence, keep the most direct source, or state the point once and cite one representative.
3. **No repeated citation of the same source within a paragraph; no consecutive citation across adjacent paragraphs.** The first mention in a paragraph carries the citation; later references use a textual connective ("the same report"). Across a paragraph boundary, keep the occurrence where the argument leans hardest on it.
4. **Density target: 4–6 citations per 1,000 characters** (for alphabetic writing, roughly 8–12 per 2,000 words). One and a half times the target is over-citation and is a defect, not a virtue. Measure it with a script; do not estimate.
5. **The citation apparatus is a footnote, not a parenthetical id.** The body states the fact; a marker at the sentence end carries a full bibliographic entry on first use (author, title, venue, year, DOI/page) and a short form ("op. cit. n") thereafter. Source ids may remain inside the footnote or inside a document-level source list, but not in running prose.

### Supporting rule: what goes where

- **Footnote**: the bibliographic core — author, title, venue, year, page/DOI. Nothing else.
- **Document-level source list / evidence register**: URLs, local library paths, source type, stance and affiliation, credibility grade. This is the inventory layer, and it is where a reader goes to browse.
- **Body prose**: no identifiers at all. Internal numbering is an implementation detail of the repository, exposed only through the footnote.

## Consequences

### Benefits

- **The prose reads as argument**: facts are stated, sources sit underneath
- **Every citation does work**: what remains is the set a reader would actually want to check
- **Traceable on the page**: a reader holding the PDF can reach the original without the repository
- **Measurable**: density and per-sentence counts are scriptable, so the rule is enforceable in acceptance criteria
- **Survives restructuring**: footnotes renumber automatically; prose-anchored ids do not break

### Liabilities

- **Editorial judgment required**: "does this sentence need tracing" cannot be fully mechanized; a script can flag violations but not choose
- **First-pass cost**: prose written in "id-as-subject" style must be rewritten, not merely find-and-replaced
- **Footnote volume**: hundreds of footnotes lengthen the document and stress the typesetting engine (see Deliverable Typography Master for the corresponding constraint)
- **Lost browsing surface**: without a document-level source list, a reader cannot survey the evidence base; keep one if the genre expects it

## Implementation Guidelines

### Enforcement points

| Stage | Check |
|---|---|
| Section writing | before drafting, mark which sentences are "needs tracing" and which are synthesis; cite only the former |
| Section acceptance | density measured by script; per-sentence multi-citation count = 0; same-source-same-paragraph repeats = 0 |
| Independent review | recount density from the produced file; list any sentence with more than one citation |
| Fact checking | every footnote resolves to a source record; body prose contains no source ids |

Acceptance criterion wording that works: *"Citations per 1,000 characters must fall between 4 and 6; a section outside this range is rejected, not discussed."*

### Reference thresholds (worked example)

Measured on a 50,000-character Chinese literature review and two 110,000–127,000-character Chinese country reports:

| Metric | Target | Reject when | Measured before / after |
|---|---|---|---|
| Citations per 1,000 characters (CJK) | 4–6 | > 9 | 20.4 → 5.6 (review); 18.8 / 19.4 → 7.3 / 7.4 (reports, narrative sections) |
| Citations per 2,000 words (alphabetic) | 8–12 | > 18 | — |
| Sentences with ≥ 2 citations | 0 | any | 12 / 23 in a single section before rewriting |
| Same source cited twice in one paragraph | 0 (≤ 1 repeat allowed only for contrast) | > 1 | 43 occurrences in one section before rewriting |
| Same source cited in two adjacent paragraphs | 0 | any | 8 pairs in one section before rewriting |
| Source ids appearing in body prose | 0 | any | 971 occurrences before rewriting |

Footnote text length also matters for the typesetting engine: keep the bibliographic core to roughly 40–60 characters; exceeding ~80 with a long URL is one of the combinations that can stall xelatex (see Deliverable Typography Master).

### Disposition order when over the threshold

Apply in this order, and stop as soon as the section is inside the range:

1. **Merge same-claim citations** — a parenthetical carrying three sources keeps the most direct one.
2. **Drop citations on synthesis and judgment sentences** — usually the largest single win.
3. **Deduplicate within the paragraph** — first mention keeps the id, later mentions use a textual connective.
4. **Break the adjacent-paragraph repetition** — keep the occurrence the argument leans on.
5. **Rewrite index-style enumerations** — "A (id), B (id), C (id) each studied X" becomes one general statement citing one or two representatives.
6. **Only then** consider splitting a paragraph or moving material into a table in the source register — never into the prose body.

### What a rewritten passage looks like

Before (2.4 citations per 100 characters, ids as sentence subjects):

> SRC-034 records the same pattern in a different platform. SRC-071 uses 2018 data to argue…, while SRC-067 asserts… (SRC-765, SRC-519). The three do not contradict each other on the existence of the tactic, but they diverge on its effect (SRC-619, SRC-083, SRC-520).

After (0.4 per 100 characters, ids only in footnotes):

> The same pattern appears on a second platform, and two further studies using 2018 data reach opposite conclusions about its effect.[^12] They agree that the tactic exists; they disagree on whether it works.[^13]

The rewrite moves the sources out of the sentence subject position, keeps one citation per sentence, and lets the footnote carry the identifiers.

### Measurement script (sketch)

```python
import re
body = open('final_report.md', encoding='utf-8').read()
body_no_refs = re.sub(r'SRC-\d{3}', '', body)          # drop ids before counting cells
chars = len(re.findall(r'[\u4e00-\u9fff]', body_no_refs))
cites = len(re.findall(r'\[\^\d+\]', body))
print(f'{cites / chars * 1000:.1f} citations per 1000 chars')  # target 4–6
```

Also count, per sentence and per paragraph: sentences with two or more markers, and repeated markers within a paragraph. All should be zero.

### Rewriting patterns

- `Source X argues that P` → `P` + footnote (the source is not the subject of the sentence)
- `P (SRC-1; SRC-2; SRC-3)` → `P`, cite the most direct source; if all three matter, say what each contributes in text and cite one
- Judgment sentence with a citation → remove the citation; if the judgment needs support, the support belongs in the preceding evidentiary sentence
- Repeated citation in the same paragraph → keep the first, use "the same survey" / "that report" afterwards

### What not to do

- **Do not move citations into tables to lower the density.** A table of "source id | what it contributed" satisfies a numeric check while destroying the prose and, in genres that avoid tables, violating a separate rule.
- **Do not delete a source that is the only support for a claim.** If a claim loses all support, either restore a citation or delete the claim.
- **Do not confuse "no measurement" with "zero result"** when deciding whether a sentence needs a citation — both are claims and both are traceable.

## Related Patterns

- **[Verifiable Data Lineage](./QUA-03-verifiable-data-lineage.md)**: supplies the numbering this pattern consumes; that pattern guarantees the id resolves, this one governs where the id appears
- **[Deliverable Typography Master](./STR-11-deliverable-typography-master.md)**: renders the footnotes at the page foot and must survive their volume
- **[Pandoc-Ready Markdown Format](./STR-08-pandoc-ready-markdown.md)**: defines the `[^n]` / `[^n]:` mechanism
- **[Embedded Quality Standards](./QUA-01-embedded-quality-standards.md)**: traceability clause that this pattern operationalizes

## Checklist

When designing the system, confirm the following:

- [ ] The methodology file states the five rules and the numeric density target, in checkable language
- [ ] Section-writing blueprints instruct the writer to classify sentences before drafting (needs tracing / synthesis)
- [ ] Section acceptance includes a scripted density measurement and per-sentence / per-paragraph repeat counts
- [ ] The independent review stage recounts density from the produced file rather than trusting the draft
- [ ] Body prose contains no source ids; the ids live in footnotes and the document-level source list
- [ ] Footnote text carries the bibliographic core; URLs and local paths live in the source list
- [ ] No table is used as a container for citation load