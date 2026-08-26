# Capability map

Load only the routes needed for the request. Biosci-S preserves the installed skills' specialized capabilities by orchestrating them rather than copying or weakening their rules.

| Installed skill | Capability retained in Biosci-S |
|---|---|
| `paper-search-pro` | OpenAlex, Semantic Scholar, Crossref, PubMed, arXiv, NSSD and yiigle; Chinese-native search; journal-tier filters; HTML, BibTeX, RIS, CSV and PRISMA-S output |
| `literature-review` | Multi-database systematic, scoping and comprehensive review; screening, synthesis, citation styles and review artifacts |
| `firecrawl-research-index` | Semantic paper-index search, structural expansion, related-paper discovery and in-body verification |
| `firecrawl-research-papers` | Paper, preprint, whitepaper and technical-report retrieval and synthesis |
| `citation-management` | OpenAlex, PubMed and Google Scholar discovery; DOI and metadata validation; BibTeX generation |
| `last30days-bio` | Time-bounded PubMed, Europe PMC, preprint, NCBI, ENA, UniProt, PDB and arXiv searches for biology and pathogens |
| `biopython` | Programmatic NCBI/PubMed Entrez search and batch processing |
| `database-lookup` | Reproducible public-API queries with endpoint, filters, pagination and provenance |
| `instsci` | DOI batches, publisher records, lawful institutional-access workflows and closed-access verification |
| `firecrawl-search` | Web and scholarly-site discovery plus result-page extraction |
| `anysearch` | Real-time, vertical and parallel web search with URL extraction |
| `pyzotero` | Search, read, export and organize the user's Zotero library and attachments |
| `last30days` | Recent web, GitHub and community evidence; never substitute this for scholarly verification |
| `firecrawl-deep-research` | Grey literature, institutional reports and multi-step web research |

## Source priority by task

- Biomedical: PubMed, Europe PMC, Crossref, OpenAlex, Semantic Scholar, bioRxiv, medRxiv.
- Pathogen genomics: add NCBI, ENA, UniProt and PDB.
- Computing and quantitative methods: add arXiv and relevant technical reports.
- Chinese literature: add NSSD and yiigle; use publisher or DOI records for verification where possible.
- Existing collection: search Zotero first, then update or expand from live databases.
- Guidelines and grey literature: search WHO, CDC, ECDC, government, university and recognized society domains; label separately from peer-reviewed papers.

If a route lacks credentials, network access, or a callable tool, record that limitation and continue with independent available sources. Never silently pretend that source was searched.
