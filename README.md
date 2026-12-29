# AI Answer Source Index

Protocol and aggregated datasets for measuring which sources AI answers cite, with explicit denominators.

Version: v0.1.0 (2026-12-29)

## Why this exists

A source count without a denominator is not a measurement. This index records, for a fixed set of queries, which sources an AI answer surface cites — and how many queries produced an answer at all — so shares can be read against the base they came from.

## Protocol

1. Fix the query set before collecting. Each index below uses 50 queries in Brazilian Portuguese (PT-BR).
2. Run each query once per surface and record whether an AI answer was produced. The denominator is the number of queries that produced an answer on that surface, not the number attempted.
3. Record every cited source (chip / reference) per answer, by domain.
4. Aggregate by domain: queries citing the domain, share of answered queries, and total citations.
5. Report numerators and denominators together (for example, 1/50), never a bare percentage.
6. Keep surfaces separate. A citation on one surface is not evidence about another.
7. Publish aggregated tables only. No raw screenshots, no personal data, no per-user data.

## Aggregated dataset: PT-BR, December 2026

Two indexes, 50 queries each, collected in December 2026. Full write-up: https://camillodantas.com/who-took-linkedins-seat-ai-answer/

### Headline finding: LinkedIn

| Surface | Queries answered | Queries citing LinkedIn | Share |
|---|---|---|---|
| Google AI Overview (PT-BR) | 50/50 | 1 | 1/50 |
| ChatGPT (PT-BR) | 49/50 | 3 | 3/49 |

LinkedIn appears in 1 of 50 Google AI Overview answers and 3 of 49 ChatGPT answers in this sample. The seat it might once have held is occupied by other sources, listed below.

### Google AI Overview (PT-BR) — top cited domains, 50 answered queries

| Domain | Queries citing | Share | Citations |
|---|---|---|---|
| youtube.com | 37 | 74% | 66 |
| sebrae.com.br | 18 | 36% | 24 |
| gov.br | 17 | 34% | 31 |
| instagram.com | 15 | 30% | 25 |
| g1.globo.com | 13 | 26% | 19 |
| facebook.com | 11 | 22% | 16 |
| linkedin.com | 1 | 2% | 1 |

### ChatGPT (PT-BR) — top cited domains, 49 answered queries

| Domain | Queries citing | Share | Citations |
|---|---|---|---|
| sebrae.com.br | 18 | 37% | 21 |
| gov.br | 11 | 22% | 16 |
| youtube.com | 8 | 16% | 11 |
| g1.globo.com | 5 | 10% | 5 |
| linkedin.com | 3 | 6% | 3 |

Machine-readable aggregated data: `data/aggregated-2026-12-pt-br.csv` in this repository.

## Source datasets

- PT-BR AI Overview citations (CSV): https://camillodantas.com/assets/datasets/pt-br-ai-overview-citations-2026-12.csv
- PT-BR ChatGPT citations (CSV): https://camillodantas.com/assets/datasets/pt-br-chatgpt-citations-2026-12.csv
- Query-level PT-BR data (CSV): https://camillodantas.com/assets/datasets/pt-br-queries-2026-12.csv
- Methodology: https://camillodantas.com/methodology/

## Limitations

- One collection window (December 2026), one language (PT-BR), 50 queries per index. Results describe this sample, not AI answers in general.
- Citation presence is not ranking, traffic, or endorsement.
- Surfaces change without notice; re-running the same protocol later measures a different system.

## License

MIT. See `LICENSE`.
