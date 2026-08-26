# Biosci-S and Zotero integration

Use `pyzotero` as the Zotero adapter. Biosci-S supplies verified literature records; Zotero supplies the user's existing items, collections, tags, notes, attachments, and indexed full text.

## Connection modes

| Mode | Capability | Authorization |
|---|---|---|
| Local MCP/CLI | Search library, collections, tags, children and indexed PDF text | Zotero running with local API enabled; no API key |
| Local pyzotero API | Read bibliographic records and collections | Same as above; read-only |
| Zotero Web API | Read and write synced user/group libraries, notes, tags and attachments | `ZOTERO_LIBRARY_ID`, `ZOTERO_API_KEY`, optional `ZOTERO_LIBRARY_TYPE`; key must have needed scopes |

Never print or store API keys in the skill, reports, notes, or project files. If write credentials are unavailable, complete the read/search/compare phase, export an importable RIS/BibTeX/CSV file if requested, and report that automatic write-back is unavailable.

## Zotero to Biosci-S

1. Resolve the library and collection. Prefer an explicit collection key. If a name maps to multiple collections, show their paths/keys and obtain the intended target before writing.
2. Read top-level bibliographic items plus required children. Preserve each `item key`, `version`, collection key, tags, notes, and attachment metadata.
3. Send DOI, PMID, PMCID, title, creators, date and abstract into the Biosci-S discovery and truth gates.
4. Search live databases for missing metadata, corrections, retractions, related versions, citations and legal OA full text.
5. Return a comparison plan before changing Zotero.

## Biosci-S to Zotero

For each confirmed search result, search the target library in this order:

1. normalized DOI;
2. PMID, PMCID, arXiv or preprint identifier;
3. normalized title plus first author and year.

Exactly one match means update that item in place and preserve its item key. No match means propose creation. Multiple or contradictory matches mean `conflict`; do not merge automatically.

Use a valid Zotero item template and validate fields before creation. Before updates, retrieve the latest item and retain its version; use optimistic locking or abort when the version changed. Never delete or merge items unless the user separately requests that destructive action.

## Field ownership and conflicts

| Field | Default rule |
|---|---|
| DOI, PMID, PMCID, title, journal, date, creators | Fill missing values from verified authority; do not overwrite a non-empty conflicting value without preview |
| Abstract | Fill when empty; replace only with explicit approval |
| User tags | Preserve exactly |
| Automated tags | Add with `biosci-s:` prefix; never remove user tags |
| Notes | Add a new dated child note headed `Biosci-S verification`; never overwrite existing notes |
| Collections | Add target collection membership; do not remove existing memberships |
| URL | Prefer DOI or authoritative record landing page |

The verification note should contain retrieval date, verification status/sources, identifiers, full-text status, query or search-run ID, and a concise relevance summary. Do not copy large abstracts or copyrighted full text.

## Attachments

Attach only a verified legal OA PDF, repository manuscript, or user-authorized local file. Confirm that title or DOI matches the parent item. Before upload, compare existing attachment URL, filename, DOI/title evidence, and file hash when available. Do not duplicate an existing attachment. Prefer a stable linked URL when storage upload permission is absent. Never attach paywalled files obtained by bypassing access controls.

## Mutation gate

Read-only search, comparison, deduplication and preview require no write confirmation. Before the first external write, state the target library/collection and counts of proposed creates, updates, notes/tags, and attachments, then obtain write authorization unless the user's current request explicitly authorized those exact writes. Stop on permission failure, version conflict, ambiguous collection, or metadata conflict; preserve successful prior operations and report partial completion.

## Sync report

Return target library and collection key, connection mode, retrieval time, and item-level outcomes grouped as `created`, `updated`, `unchanged`, `conflicted`, `skipped`, and `failed`. Include Zotero item keys for existing or newly created records, but never credentials.
