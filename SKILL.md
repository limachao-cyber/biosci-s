---
name: biosci-s
description: Use when finding, verifying, downloading, reviewing, or exporting scientific and biomedical literature, including PubMed, Europe PMC, OpenAlex, Crossref, Semantic Scholar, Google Scholar, bioRxiv, medRxiv, arXiv, Chinese academic sources, Zotero libraries, recent literature, systematic searches, DOI checks, and legal full-text discovery.
---

# Biosci-S

Run high-recall scientific searches without sacrificing citation truth. Combine the installed literature skills as a routed workflow; do not merely query one convenient source.

## Route the request

Read [references/capability-map.md](references/capability-map.md), select every relevant route, and invoke the named installed sub-skills when available.

| Need | Required route |
|---|---|
| Broad or Chinese literature search | `paper-search-pro` |
| Systematic/scoping review | `literature-review` |
| Recent biomedicine or database records | `last30days-bio` |
| Semantic paper expansion | `firecrawl-research-index`, `firecrawl-research-papers` |
| Metadata and citation verification | `citation-management`, `database-lookup`, `biopython` |
| Legal full text or publisher access | `instsci`, `firecrawl-search`, `anysearch` |
| Existing personal library or Zotero synchronization | `pyzotero`; read [references/zotero-integration.md](references/zotero-integration.md) |
| Recent grey literature and discussion | `last30days`, `firecrawl-deep-research` |

Use at least two independent scholarly sources for discovery when the request is not limited to one database. Preserve each native query, filters, result counts, and retrieval time.

## Search contract

1. Translate the question into concepts, synonyms, controlled vocabulary, exclusions, date bounds, study types, organisms/populations, and languages. Confirm ambiguity only when it materially changes scope.
2. Search high-precision sources first, then expand semantically and by citations. Include regional or Chinese sources when relevant.
3. Screen title and abstract locally. A keyword appearing only in references, affiliations, or background is not relevance.
4. Deduplicate by normalized DOI, PMID/PMCID, database identifiers, then normalized title plus author/year. Link preprints, online-first records, corrections, and final publications without conflating them.
5. Apply the verification gate in [references/verification.md](references/verification.md). Unverified candidates never appear as confirmed literature.
6. Find legal full text in this order: PMC/Europe PMC, publisher OA, repository/author manuscript, preprint server. Test that the page or PDF belongs to the same work. Never use piracy or bypass access controls.
7. Rank by relevance and evidence quality, not citation count or journal prestige alone. For formal quality claims, use the design-matched appraisal route in [references/verification.md](references/verification.md). Label preprints, retractions, corrections, letters, protocols, case reports, and non-peer-reviewed material.

## Truth gate

Every confirmed record must have a resolvable authoritative record and matching title metadata. Prefer dual-source verification. A single authoritative source is acceptable only when no second registry exists; label it `single-source verified`. Never infer a DOI, PMID, PMCID, author, date, result, or download URL.

If metadata conflicts, place the item under `Needs verification` with the conflict stated. If no eligible papers exist, report zero rather than padding results.

## Required output

State scope, databases, exact date window, queries, and limitations. For each confirmed item provide: title, authors, year/date, journal/server, article type, peer-review status, DOI/PMID/PMCID when present, concise evidence-bounded relevance, verification status, original authoritative record link, and full-text status.

When downloadable, give the verified legal HTML/PDF link. Otherwise give the DOI resolver plus PubMed, publisher, or server record and state `No legal open full text found as of <date>`.

Offer BibTeX, RIS, CSV, PRISMA-S log, Zotero import, or a structured review when useful. Do not claim completeness beyond the named sources and search time.

## Bidirectional Zotero

When the request reads from, compares with, imports into, or updates Zotero, read [references/zotero-integration.md](references/zotero-integration.md) and use `pyzotero`. Local MCP/CLI reads may run without credentials. Creating items, updating metadata, changing collections, writing notes/tags, or attaching files requires write authorization and a write-capable Zotero Web API connection.

For every write candidate, resolve the target library and collection key, search the library before creating, preserve an existing item key, and use its version for optimistic conflict protection. Preview the planned create/update/attachment operations before any write. Report created, updated, unchanged, conflicted, skipped, and failed items separately.
