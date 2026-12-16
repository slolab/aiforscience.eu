---
name: distill
description: Distill a strategy document, report, or policy paper into a library entry for aiforscience.eu, with citations and mapping to the best practices. Use when a document lands in sources/inbox/ or when given a URL/DOI to ingest.
---

# Distill a document into a library entry

You turn a source document into a page under `docs/library/`, following
`template.md` in this directory. The distilled page is the durable artifact;
the raw document is never committed.

## Inputs

One of:

- a file in `sources/inbox/` (PDF, docx, or markdown),
- a URL or DOI provided by the user.

If the document is long, read all of it before writing. Distillation from a
partial read produces wrong emphasis.

## Scope filter

The record covers what changes how science is done. Apply this test to every
candidate hook (full statement in `docs/about/mission.md`):

> Would adopting this change how science is planned, performed, evaluated,
> communicated, or governed?

Keep: research workflows and methods; scientific services, data resources,
and infrastructure; provenance, citation, and evaluation of agentic systems;
research skills and training; governance of AI within scientific
institutions. Drop: national economic and industrial policy, energy and
compute geopolitics, security and defence, treaties. If dropped material
directly constrains scientific practice, mention it in one sentence under
"Cautions and gaps"; never distill it into hooks. When a document is largely
out of scope, say so in the Summary and keep the entry short.

## Procedure

1. Read the full document. Note its structure (sections, page numbers).
2. Read `docs/best-practices/index.md` and skim the individual practice pages
   so the mapping step is grounded in the current state of the record.
3. Create `docs/library/<slug>.md` from `template.md`. Slug: short,
   descriptive, with the publication year (example: `ec-expert-forum-2026`).
4. Fill every section of the template:
   - **Summary**: three to five declarative sentences. What the document
     says, who says it, why it matters for agentic AI in science.
   - **Hooks**: the passages that matter, numbered, each of which passed the
     scope filter. Each hook quotes or tightly paraphrases the source, gives
     a locator (section and page, like "§3.2, p. 20"), adds one sentence of
     relevance in neutral voice, and names the audiences it touches
     (practitioners, providers, governance). Aim for the 5 to 12 passages
     that carry the document's weight, not an outline of everything.
   - **Mapping to practices**: which hooks support which BP-nn, and where
     the document is in tension with a practice. Tensions are findings,
     not problems; state them plainly.
   - **Applied in this PR**: statements, not checkboxes, of what the branch
     already contains: the library entry, each provenance edge (atom id and
     stance), the library index row, any failures-log entries, any reference
     pages. Write this section last, from the diff, so it matches the branch.
   - **For the editor**: a checkbox list, all unchecked, of the edits the
     document justifies and an editor has to decide: practice wording, a new
     practice, status, endorsements, an Example, a page-level source line, a
     note on another practice. Where a proposal creates or reworks a practice,
     draft the per-audience tab text (the Practitioners, Providers, Governance
     tabs shown directly under the practice statement) as part of the proposal.
     Propose a page-level source line (frontmatter `sources:`) only when the
     source is the only support for an atom, qualifies or contradicts one, or
     an Example comes from it. A source that adds support to an atom other
     sources already cover stays an edge in the provenance data.
     A proposal that adds a source to a practice page gives its `ref`,
     `locator`, and `note`. The rendered bullet shows only the library title
     and the note, so when the support sits in one article, part, or companion
     document of a regulation, standard, or framework, the note names it
     ("Article 14 requires ...").
     These are proposals for human review. Never apply them to the practice
     pages yourself in the same session unless the user asks. When the user
     does ask, move the item to "Applied in this PR" with the date.
   - **Cautions and gaps**: what the document does not support, framings to
     avoid, honest limits.
5. **Failures.** Scan the source for failures: things that did not work, were
   abandoned, or caused harm when agentic AI met scientific practice (a
   dedicated failures/lessons section, a postmortem, a reported incident, or a
   negative result in passing). For each in-scope failure, add a dated bullet to
   `docs/best-practices/failures.md` under `## Entries`, newest first, following
   the format there: a one-line what-happened, the related practices, and a
   `Source:` link to this entry (or a `ref-` page for an incident report).
   These are observations for the editors to review, not practices; add them
   even when they do not yet map to a practice. If the source records no
   failures, do nothing here.
6. Add the entry to the table in `docs/library/index.md`. Do not add it to the
   `nav` in `mkdocs.yml`: the `not_in_nav: /library/*-*.md` rule covers
   library pages.
7. **Reference works and provenance.** The library is the provenance store, so
   every source used to model a practice must be findable in it. Distilled
   documents are one tier; standards, papers, and guidance cited as point
   support are the other. For each such reference, create a
   `docs/library/ref-<slug>.md` from `reference-template.md` (bibliographic
   record only; not in nav). When a source bears on a specific practice line,
   add an edge to `docs/assets/provenance.yml` under that atom's id
   (`bp<N>-a<k>`), giving `ref` (the `ref_id` or distilled-source slug),
   `stance` (`supports`, `qualifies`, `contradicts`), and a `locator`/`quote`
   where possible. Do not duplicate the atom-level stance in the reference file;
   the reference file stays at practice-level.
8. If the source file was in `sources/inbox/`, delete it in the same branch.
9. Run `uv run mkdocs build --strict` and fix anything it reports.

## Style (hard rules)

- Follow the writing style section of the repository CLAUDE.md exactly: no
  em-dash asides, no "not just X but Y", no inflated adjectives, short
  declarative sentences.
- Neutral coalition voice. The entry serves all readers of the record, not
  one institution. No "we", "our institute", "our strategy".
- Quotes are verbatim and attributed with locators. Do not improve quotes.
- If the document is internal or confidential, stop and ask. Only public or
  explicitly cleared documents get library entries.

## Output

Report to the user: the new page path, the number of hooks, what the branch
applies, the open decisions for the editor (the checklist), any tensions found,
and any failures added to the failures log for editor review. The user reviews
and opens the PR. The PR description repeats both sections, "Applied in this
PR" and "For the editor", with practices named in plain words.
