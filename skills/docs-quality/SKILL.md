---
name: docs-quality
description: Quality reference for a Markdown documentation (MkDocs, Zensical, Material for MkDocs...) — one page = one role according to its type (separation of concerns), conciseness adapted to the type, links between pages, no duplication, consistent metadata, freshness — with a review checklist and a metrics script (length per type, inbound/outbound links, orphan pages, absolute links, descriptions, fallback types, single-page or out-of-vocabulary tags). Use it to write or edit a page according to these objectives, to check that a page matches its type, or to measure a section (e.g. « rédige une page sur X », « cette page respecte-t-elle son type ? », « mesure la rubrique DevOps »); a full review of a set of pages goes through the docs-review skill, which builds on this one.
---

# Documentation quality reference

## Contents

- `references/objectives.md`: quality objectives (role of pages by type,
  duplication, conciseness, links, metadata, freshness).
- `references/review-checklist.md`: checklist to apply to a page.
- `scripts/metrics.py`: objective metrics for a set of pages.

## Project conventions

Expected format (pages under `docs/`, YAML front matter with optional `type`,
`description` and `tags`, relative internal links, `.docs-quality.yml`): see
`README.md`.

Project conventions **take precedence** over the skill defaults. Read them
before applying the reference:

- `AGENT.md` / `CLAUDE.md`: writing rules, metadata, navigation;
- the typology page if any (e.g. `docs/types/index.md`);
- `mkdocs.yml`: nav, plugins (tags, exclude), extensions;
- `.docs-quality.yml` at the root: word limits per type (`max_words`), description
  length, required fields, fallback types, tag vocabulary, exclusions.

Write in the language of the documentation (e.g. French pages stay in
French), whatever the language of this skill.

## Metrics

From the repository root:

```bash
uv run .claude/skills/docs-quality/scripts/metrics.py --scope docs/devsecops
```

- Inbound links are computed over the whole site; the report is limited to
  the scope (`--scope`, whole site by default).
- Options: `--docs` (source folder, default `docs`), `--config` (default
  `.docs-quality.yml`), `--mkdocs` (default `mkdocs.yml`), `--format json`.
- If the skill is installed elsewhere (e.g. `~/.claude/skills/`), adapt the
  script path.

Metrics guide the review but do not replace reading: a long page may be
justified, a useful link may be missing without the script noticing.

## Applying the reference

- **When writing**: choose the page type from the roles table, check that no
  page already covers the subject (otherwise complete or link it), add at
  least one inbound link from an existing page and outbound links to related
  pages, stay within the type's word limit.
- **When checking a page**: apply `references/review-checklist.md` and report
  each gap with a proposed fix.
- **For a set of pages** (section, theme): use the `docs-review` skill.
