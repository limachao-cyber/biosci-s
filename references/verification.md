# Record and full-text verification

## Confirmed-record gate

A record may enter the confirmed results only when all applicable checks pass:

1. The authoritative record resolves successfully: PubMed/PMC, DOI registry, publisher, preprint server, or repository.
2. Normalized title matches across the result and authoritative record. Minor punctuation and subtitle differences are acceptable.
3. DOI, PMID, PMCID and other identifiers map to the same work; never synthesize a missing identifier.
4. Publication date is inside both lower and upper bounds. Database indexing date alone is not publication date. Exclude future-dated leakage.
5. Title or abstract establishes topical relevance. Full-text-only incidental mentions do not qualify unless the user requests them.
6. Retraction, correction, expression of concern, preprint and publication-version status is checked and disclosed.

Preferred verification pairs include PubMed plus Crossref, Europe PMC plus publisher, Crossref plus publisher, or preprint server plus subsequent journal record. If only one authoritative source exists, label the result `single-source verified`.

## Deduplication order

1. Lowercase, trim and normalize DOI URLs to bare DOI.
2. Match PMID, PMCID, arXiv, bioRxiv/medRxiv and repository identifiers.
3. Compare normalized title, first author and publication year.
4. Preserve relationships among preprint, accepted manuscript, version of record, correction and retraction.

## Full-text gate

Classify each item as one of:

- `OA-PDF verified`
- `OA-HTML verified`
- `Repository manuscript verified`
- `Preprint verified`
- `Subscription/abstract only`
- `No legal open full text found as of YYYY-MM-DD`

A download is verified only when the destination resolves, is a document or genuine article page, and its title or DOI matches the record. A HTTP 200 response, a URL ending in `.pdf`, or an aggregator button alone is insufficient. Prefer stable landing pages over expiring signed URLs.

Always provide the original authoritative record link. For non-downloadable works, provide `https://doi.org/<doi>` when a DOI exists and the PubMed, publisher, or server landing page. Do not use Sci-Hub, credential bypass, copied session URLs, or unlicensed mirrors.

## Audit fields

Record database, native query, filters, pages, raw count, excluded count and reasons, deduplicated count, verification sources, retrieval timestamp and timezone, plus unresolved source limitations. These fields distinguish reproducible coverage from a claim of universal completeness.

## Evidence-quality route

Use a named appraisal only when the request asks for high-quality evidence, risk of bias, grading, or systematic-review screening:

| Study type | Appraisal route |
|---|---|
| Randomized trial | RoB 2 |
| Non-randomized intervention | ROBINS-I |
| Diagnostic accuracy | QUADAS-2 |
| Systematic review | AMSTAR 2 |
| Prognostic study | PROBAST or QUIPS, chosen to match the design |
| Overall body of evidence | GRADE |

Do not generate a score from title or abstract alone. If the full methods and results are unavailable, state `quality appraisal not completed` and provide only a cautious design-based priority. Keep relevance, methodological quality, and publication status as separate fields.
