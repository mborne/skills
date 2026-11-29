# Review checklist

Apply to each page in scope. Items marked (metric) are provided by
`scripts/metrics.py`.

## Role

- [ ] The `type` matches the content (see the roles table in
      `objectives.md`).
- [ ] The page contains no content belonging to another role (procedure in a
      concept, lecture in a guide, substance in a section home).
- [ ] The title (H1) describes the subject of the page.
- [ ] The type is not a fallback type (metric); otherwise propose an existing
      type, a merge with a neighbouring page or a new type.

## Duplication

- [ ] The notions explained are not also explained elsewhere on the site
      (keyword search).
- [ ] The tools and resources mentioned are not also mentioned in other pages
      without links between them (search for the name or domain of each
      external link).
- [ ] The page does not paraphrase the official documentation beyond what is
      useful.

## Conciseness

- [ ] Length within the type's word limit (metric) or justified overrun.
- [ ] The beginning of the page says what it brings.
- [ ] No repetition or empty introduction.
- [ ] Enumerations and comparisons as lists or tables.

## Links

- [ ] At least one inbound link from the text of another page (metric).
- [ ] At least one outbound link to a page of the site (metric).
- [ ] Tools and notions that have a page are linked to it.
- [ ] No absolute link to the published site (metric).
- [ ] "Resources" section in the project format.

## Metadata

- [ ] Required fields present, description within the project's length
      limits (metric).
- [ ] Tags follow the vocabulary, no single-page tag (metric).

## Freshness

- [ ] Commands and versions up to date or dated.
- [ ] Code examples tested or sourced.
- [ ] AI mention present if the page was written with AI assistance.

## Pages with lighter criteria

- Generated indexes (tag listings): metadata and introduction only.
- Home pages (theme, section): role (short introduction + links), links, and
  **the text of cards and links matches the content of the target pages**
  (announced subjects actually covered, no subject forgotten).
- Code examples (`README.md`): role, links to the page using them.
