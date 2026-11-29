---
name: docs-review
description: Review of a set of Markdown documentation pages (section, theme, list of pages of an MkDocs / Zensical site) building on the docs-quality skill reference — scope definition, metrics, page-by-page check, duplicate search, report of ranked findings and proposed batches of fixes, with no change before approval. Use it whenever the user asks to review, proofread, audit or improve the quality of a section, theme or docs-as-code site, to reduce duplicates or to improve links between pages (e.g. « revois la rubrique DevSecOps », « audite le thème IA », « relis ces pages »), even without naming this skill.
---

# Documentation review

Builds on the **`docs-quality`** skill: load it and read its references
(`references/objectives.md`, `references/review-checklist.md`) before
starting.

## Principle

- The review applies an **explicit reference** (`docs-quality`), not gut
  feeling.
- It **produces a report**; fixes are only applied after approval, in
  consistent batches (one PR per theme or section).
- It targets structure, conciseness, links and consistency, not the author's
  style.
- The report is written in the language of the documentation and of the user.

## Steps

1. **Read the project conventions** (see `docs-quality`, "Project
   conventions" section).
2. **Define the scope** with the user: a theme, a section or a list of pages.
   Avoid reviewing a whole site at once; start with a small scope to tune the
   checklist and word limits.
3. **Measure** the scope with the `docs-quality` script.
4. **Read each page** and apply the `docs-quality` checklist.
5. **Search for duplicates**: for each notion explained and each tool or
   external resource mentioned in the scope, search (`grep` on the name or
   domain) whether it also appears elsewhere on the site. This is the step
   that reveals most missing links between pages.
6. **Assess the whole**: splitting or merging pages (very short pages under
   the same section, pages with a fallback type), missing pages, links between
   pages in scope and with the rest of the site (including home pages of other
   themes), consistency of types.
7. **Write the report** (format below) and submit it to the user.
8. **Only after approval**, apply the selected batches, then rerun the
   metrics, the Markdown linter, the link check and the project's strict
   build.

## Report format

```markdown
# Quality review: <scope>

## Summary
<3 to 5 lines: overall state, main issues, estimated effort>

## Metrics
<table from the script, limited to the gaps>

## Findings per page
### <title> (`path`, type)
- [Major] <finding> → <proposal>
- [Minor] <finding> → <proposal>

## Cross-cutting findings
<duplicates between pages, missing links, splitting or merging pages, types to revisit>

## Proposed batches
<ordered batches of fixes, each deliverable in one PR>
```

Levels:

- **Major**: page role not respected, duplicated content, wrong or outdated
  information, page unreachable without the menu.
- **Minor**: length, missing link, wording, imprecise metadata.

## Points of attention

- Merging or deleting a page breaks published URLs: include the redirects
  (e.g. `redirects` plugin in `mkdocs.yml`) in the batch.
- Propose to **move** rather than delete: content outside the page's role
  often belongs in another page (existing or to be created).
- Report a missing AI mention on a page written with AI assistance, according
  to the project rule.
- Generated pages (tag indexes, listings) and code examples are reviewed with
  lighter criteria (see the checklist).
- If word limits or the checklist prove unsuitable, say so in the report and
  propose adjusting `.docs-quality.yml` or the project conventions.
