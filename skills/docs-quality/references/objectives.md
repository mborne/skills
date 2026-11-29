# Quality objectives

Generic objectives; project conventions (types, word limits, vocabulary)
refine or replace them.

## 1. One page, one role (separation of concerns)

Each page has **one type** that defines what it contains and what it delegates
to other pages.

| Role                 | Contains                                         | Links to                           |
| -------------------- | ------------------------------------------------ | ---------------------------------- |
| Concept              | Definition, stakes, how it works, short examples | How-to guides, tool pages          |
| How-to guide         | Prerequisites, steps, verification               | Concept (for the "why"), tool page |
| Tool page            | Overview, installation, common usages, resources | Concepts and guides using the tool |
| Overview (panorama)  | Commented selection, selection criteria          | Detailed tool and concept pages    |
| Best practices       | Justified recommendations                        | Concepts, implementation guides    |
| Section / theme home | Short introduction, links to pages               | The pages of the section           |

Signs of a role not respected:

- a concept that walks through a step-by-step procedure;
- a guide that lengthily re-explains a notion covered elsewhere;
- a section home page carrying substantive content;
- a page mixing lasting principles and dated commands.

## 2. No duplication

- A notion is **explained in a single place**; other pages summarise it in
  one sentence and link to it.
- Do not paraphrase a tool's official documentation: keep what is useful to
  the site's readers and link to the source.

## 3. Conciseness

- Length depends on the role: word limits per type (`max_words` in
  `.docs-quality.yml`, words excluding code blocks). Beyond that, consider splitting the page.
- The page starts with what it brings: first sentence or "key points" box
  consistent with the `description`.
- Remove repetitions, empty introductions and generalities with no value for
  the reader.
- Prefer lists and tables to paragraphs for enumerations and comparisons.

## 4. Links between pages

- Each page has **at least one inbound link in the text** of another page
  (the menu and tag indexes are not enough).
- Each page has **at least one outbound link** to a related page of the site
  (parent notion, page of a mentioned tool, sibling page).
- A tool or notion that has its own page is linked to that page rather than
  to an external site.
- Internal links are **relative** (to the `.md` file), not absolute to the
  published site URL.
- "Resources" sections follow a consistent format.

## 5. Consistent metadata

- `type` matches the actual content of the page; a fallback type (e.g.
  `Document`) calls for reclassification.
- `description` summarises what the page brings (length set by the project).
- Tags follow the controlled vocabulary; a tag used by a single page should be
  removed or generalised.

## 6. Freshness and reliability

- Commands and code examples are tested or taken from the official
  documentation.
- Time-sensitive information (versions, project status) is dated or links to
  an authoritative source.
- Dead or redirected external links are fixed.
- Content written with AI assistance carries the mention required by the
  project and has been proofread.
