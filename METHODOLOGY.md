# Methodology

OMNINEWS is the public, read-only output archive of **OMNITHEON**, a local-first, personal AI research agent. This page explains how entries are produced, how confidence is scored, and what the archive does and does not claim.

## How reports are produced

1. **Collection** — public information is gathered from RSS feeds, public APIs, and manually curated imports.
2. **Processing** — items are deduplicated, normalized, and tagged.
3. **Analysis** — facts, claims, statistics, and quotes are extracted; sources are compared to identify corroboration, conflicts, and coverage gaps.
4. **Synthesis** — analysis reports add structured scenarios; research dossiers compile evidence without forecasting.
5. **Publication** — final Markdown files are copied into this archive with normalized metadata, an auto-generated index, and a clean summary.

## Entry types

- **Reports** contain the full analysis: source bibliography, fact/claim breakdown, conflicting reports, scenarios, and confidence assessment.
- **Research** dossiers focus on evidence compilation and source review, without scenario forecasting.

## Confidence scale

Overall confidence is a composite of source reliability, source diversity, corroboration, conflicts, and data gaps.

| Score | Level | Interpretation |
|-------|-------|----------------|
| 0.80–1.00 | **High** | Multiple reliable sources corroborate key findings; low conflict |
| 0.60–0.79 | **Moderate** | Key findings supported by reliable sources, with some conflicts or gaps |
| 0.40–0.59 | **Low** | Significant conflicts, lower-reliability sources, or major data gaps |
| 0.00–0.39 | **Very Low** | Sparse, conflicting, or low-reliability data; highly speculative |

In rendered reports, the confidence banner uses GitHub alerts: `NOTE` (high), `IMPORTANT` (moderate), `WARNING` (low), and `CAUTION` (very low).

## Sources and uncertainty

- Each source carries a reliability estimate and a leaning tag (for example `center`, `left`, `right`, `state_<country>`, or `institutional`).
- **Conflicts are preserved, not silently resolved.** When sources disagree, both claims remain visible.
- **Consensus is not proof.** Repeated claims from a single origin are not independent corroboration.
- **Absence of coverage is information, not confirmation.** Missing evidence is reported as a gap.
- Heretic scenarios explore alternative narratives and are explicitly labeled.

## Scenarios

Analysis reports may include four scenario types: **optimistic**, **realistic**, **pessimistic**, and **heretic**. Scenarios are structured interpretations of the available evidence, not predictions. Each has its own likelihood and confidence rating.

## Limits

- Content is **AI-assisted and auto-generated** from public sources. It can contain errors, omissions, stale information, or misinterpretations.
- Reports reflect the data available at their generation date and are not continuously updated in place.
- Nothing here is professional, legal, financial, medical, or safety advice.
- The reader remains the final arbiter. Verify primary sources before acting on any claim.

## Citing this archive

Citation metadata is provided in [CITATION.cff](CITATION.cff).
