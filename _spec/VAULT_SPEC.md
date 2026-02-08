# Obsidian Vault Specification for AI-Assisted Discussion Graphs

**Version:** 0.1
**Created:** 2026-02-07
**Purpose:** A reusable standard for converting AI-assisted discussions into interoperable Obsidian knowledge graphs.

## Design Philosophy

This vault structure converts freeform conversations into a network of linked propositions. The atomic unit is not a "concept" or a "topic" but a **claim** — something that can be true or false, supported or challenged, connected to other claims. This keeps notes argumentatively alive rather than encyclopaedically inert.

Notes are separated by **voice**: source material (what an author claims) is distinct from analytical response (what emerged in discussion). Both are first-class citizens in the graph, cross-linked but never blurred.

## Note Types

### 1. Reference Notes (`references/`)
**What:** Summaries of source material — articles, books, papers, podcasts.
**Filename:** `Author Surname - Short Title (Year).md`
**Purpose:** Anchor the graph in external sources. These are relatively stable and can be shared across sessions without conflict.

### 2. Proposition Notes (`notes/`)
**What:** The core graph nodes. Each captures a single claim, insight, or argument that emerged from reading or discussion. Titled as propositions where possible.
**Filename:** Descriptive kebab-case based on the claim, e.g. `network-goods-resist-competitive-provision.md`
**Purpose:** These are the connective tissue of the knowledge graph. They link to reference notes (for grounding), to other proposition notes (for structure), and to maps (for navigation).

### 3. Maps of Content (`maps/`)
**What:** Navigational hubs that provide narrative context for a cluster of notes. Typically one per conversation or reading session.
**Filename:** Descriptive title, e.g. `Works in Progress Issues 19-21 Discussion.md`
**Purpose:** Entry points. A new reader (or a future version of you) starts here to understand the context in which the proposition notes were generated.

## Frontmatter Schema

All notes use YAML frontmatter. The schema is deliberately minimal to encourage adoption and reduce friction.

```yaml
---
type: reference | proposition | map
title: "Human-readable title"
aliases:
  - "Alternative name for linking"
  - "Another alias"
tags:
  - topic-tags
  - using-kebab-case
sources:
  - "[[Reference Note Title]]"
session: "unique-session-id"  # e.g. "2026-02-07-wip-discussion"
date_created: 2026-02-07
status: seed | developing | evergreen
---
```

### Field Definitions

- **type**: One of `reference`, `proposition`, or `map`.
- **title**: The display title. For propositions, phrase as a claim.
- **aliases**: Alternative phrasings that Obsidian can resolve links through. Important for interoperability — if another session creates a link to `[[natural monopoly]]` and your note is titled `[[network-goods-resist-competitive-provision]]`, an alias can bridge the gap.
- **tags**: Topic-level tags for filtering and search. Use consistent vocabulary across sessions. Suggested top-level tags: `economics`, `urban-planning`, `geopolitics`, `epistemology`, `institutional-design`, `technology`, `history`.
- **sources**: Links to reference notes that ground this proposition.
- **session**: A unique identifier for the conversation that generated this note. Format: `YYYY-MM-DD-short-descriptor`. Enables filtering by origin.
- **date_created**: ISO date.
- **status**: `seed` (brief, needs development), `developing` (has substance but incomplete), `evergreen` (mature, well-connected).

## Internal Linking Conventions

- Use `[[note-title]]` for internal links. Obsidian resolves by filename, so avoid folder paths in links.
- Use `[[note-title|display text]]` when the filename is awkward in prose.
- Link generously. The value of the graph comes from density of connections.
- When referencing a concept that doesn't yet have its own note, use the link anyway: `[[unwritten-note-title]]`. Obsidian will show it as an unresolved link, which serves as a prompt for future development. These are valuable — they mark the edges of your current thinking.

## Proposition Note Structure

```markdown
---
(frontmatter)
---

# Title as Claim

**One-sentence summary of the proposition.**

## Substance

The main argument, evidence, and reasoning. 2-5 paragraphs typically.
Link liberally to other notes using [[wikilinks]].

## Supports
- Evidence, examples, or related claims that strengthen this proposition.
- Each can link to another note.

## Challenges
- Counterarguments, limitations, or contradictory evidence.
- These are as valuable as supports.

## Open Questions
- Unresolved tensions or avenues for further exploration.
- Good seeds for future notes.

## Source Context
Where this idea emerged — which conversation, which article, what prompted it.
```

## Reference Note Structure

```markdown
---
(frontmatter)
---

# Author - Title (Year)

**Publication:** Journal/Magazine/Publisher
**URL:** if available

## Summary
2-4 paragraphs capturing the core argument and evidence.

## Key Claims
- Claim 1 → links to [[proposition note]] where this is developed
- Claim 2 → links to [[proposition note]]

## Methodology / Approach
Brief note on how the author supports their argument.

## Limitations
What the source doesn't address or gets wrong.
```

## Cross-Session Interoperability

The main challenge: two sessions may generate notes about the same concept. Strategies:

1. **Use aliases liberally.** If your note is `network-goods-resist-competitive-provision.md`, add aliases like `natural monopoly`, `network economics`, `network externalities`. When a future session links to any of those phrases, Obsidian will offer to resolve to your existing note.

2. **Prefer specific claims over generic topics.** A note titled `Goodharts Law` will collide across sessions. A note titled `goodhart-and-campbell-as-convergent-discovery` won't, and is more useful anyway.

3. **Use session tags for provenance.** Every note carries a `session` field. When merging vaults, you can filter by session to see what came from where.

4. **Maps of Content as session entry points.** Each conversation generates its own MOC. When merging vaults, the MOCs become the index — you can see all conversations and navigate into whichever is relevant.

5. **Accept manual curation.** Some merging will require human judgement — deciding whether two notes are really about the same thing, or resolving conflicting claims. This is a feature, not a bug. The curation process is itself a form of thinking.

## Vault Merging Procedure

When combining notes from a new session into an existing vault:

1. Copy all files into the existing vault, maintaining folder structure.
2. Open Obsidian and check for unresolved links (shown in the graph view as orphan nodes).
3. Resolve duplicates: if two notes cover the same claim, either merge them or keep both with cross-links and a note explaining the relationship.
4. Update the relevant MOC to link to the session's MOC.
5. Review the graph view for unexpected connections — these are often the most valuable output of merging.

## For AI Assistants: Generating Vault-Compatible Notes

When a user asks you to convert a conversation into Obsidian notes, follow this procedure:

1. **Identify propositions.** Scan the conversation for distinct claims, insights, and arguments. Each should be expressible as a sentence that could be true or false.
2. **Identify sources.** Create reference notes for any articles, books, or papers discussed.
3. **Create proposition notes.** One per claim. Title as a proposition. Link to sources and to other proposition notes.
4. **Create a Map of Content.** This is the session's entry point. It should provide narrative context and link to all notes generated.
5. **Use consistent frontmatter.** Follow the schema above exactly.
6. **Link speculatively.** If a proposition connects to a concept that might exist in the user's vault but wasn't discussed in this session, create the link anyway as `[[speculative-link]]`. The user can resolve it later.
7. **Separate voices.** Source claims go in reference notes. Analytical claims go in proposition notes. Cross-link between them.
8. **Tag with session ID.** Every note from this conversation should share the same session identifier.

## File Naming Conventions

- **Reference notes:** `Author Surname - Short Title (Year).md` — e.g. `Albrecht - How to Spot a Monopoly (2025).md`
- **Proposition notes:** `kebab-case-claim-summary.md` — e.g. `bell-labs-monopoly-innovation-paradox.md`
- **Maps:** `Descriptive Title.md` — e.g. `Works in Progress Issues 19-21 Discussion.md`
- Avoid dates in filenames (dates go in frontmatter).
- Avoid special characters except hyphens.
- Keep filenames under 60 characters where possible.

## Suggested Tag Vocabulary

To maintain consistency across sessions, prefer these top-level tags:

`economics`, `competition`, `monopoly`, `industrial-organisation`, `urban-planning`, `land-use`, `geopolitics`, `water`, `infrastructure`, `institutional-design`, `epistemology`, `measurement`, `technology`, `history`, `political-economy`, `coordination-failure`, `pareto-efficiency`, `uk`, `japan`, `china`, `public-policy`

Extend as needed, but check existing tags before creating new ones.
