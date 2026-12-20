# Data inventory and provenance / 데이터 출처와 구조

## Scope
The original class notebook referred to annual FIFA CSV files such as `FIFA - 2002.csv` under `/content/worldcup`. That original annual archive was not included in the project; its exact source URL and version remain unconfirmed.

The reproducible analysis now uses the separately recorded Fjelstul World Cup Database snapshots and an independent score excerpt, not the missing annual archive. The analysis selects six editions of the men's FIFA World Cup finals (2002, 2006, 2010, 2014, 2018, 2022).

| Files | Role / Source |
|---|---|
| `matches.csv`, `tournaments.csv`, `tournament_standings.csv` | Source snapshots from [Joshua C. Fjelstul's World Cup Database](https://github.com/jfjelstul/worldcup); source attribution and CC BY-SA 4.0 recorded in [provenance.json](provenance.json). Raw snapshots include data outside the analysis scope. |
| `independent_scores.csv` | 384-match score excerpt from [martj42 international results](https://github.com/martj42/international_results), used for comparison. Upstream attribution and transformation are recorded; confirm redistribution terms separately before reuse. |
| `korea_positions.csv` | Six manually transcribed final ranks; edition-specific references and historical hash notes in [README](../README.md) and [provenance.json](provenance.json). |
| `country_summary.csv`, `top10_comparison.csv`, `korea_summary.csv`, `champion_summary.csv`, `stage_summary.csv`, `legacy_comparison.csv` | Derived results of [analyze.py](../analyze.py). |
| `*_from_notebook.csv` | Historical outputs recovered from legacy notebook for comparison, not independent raw data. |

## Integrity and interpretation

- [provenance.json](provenance.json) records five hashes. Four use CRLF-to-LF normalization; the independent score excerpt preserves the recorded byte format through `../.gitattributes`.
- The 2026-12-20 validation matched all five recorded digests in a fresh checkout. This establishes consistency with the recorded snapshots, not independent proof of external accuracy or original publication dates.
- Metrics use match-end scores including extra time; penalty shootout goals are not added and shootout victories are recorded separately.
- The source and extraction details of the original notebook's missing annual archive are still unknown. Preserve the distinction between source observations and derived data.
- Before adding new datasets, verify exact URLs, versions, licensing and redistribution terms, sensitive-data exposure, source filenames, SHA-256, schema and transformation history. Dataset-specific terms do not automatically license the project's source code or other files.

See the [technical guide](../docs/PORTFOLIO_GUIDE.md) for logical data model, validation, and scope; the [project README](../README.md) includes the full methodology and chart notes.
