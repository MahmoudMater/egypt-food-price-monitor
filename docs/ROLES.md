# Team roles & work split (from Data_Wrangling_Projects.pdf)

Each member owns one part, writes its code and is questioned on it. Everyone must understand the whole pipeline.

| # | Role | Owns (code) | Owns (reports/data) | Project-1 focus |
|---|------|-------------|---------------------|-----------------|
| 1 | Files & profiling | ingest_files.py, provenance.py, profiling.py | source_evaluation.md, data_quality_report.md, MANIFEST.csv, data/raw | FAO export: skip description rows, hashes, profiling |
| 2 | API & integration | ingest_api.py, integrate.py | integration_report.md | World Bank pagination/retries; merges with cardinality checks |
| 3 | Scraping & text | scrape_wiki.py, text_features.py, tests/ | series-name breakdown table | Wikipedia cache; split series name; normalize place names |
| 4 | Cleaning | clean.py | cleaning_changelog.csv, data/rejected, unit conversion table | units, outliers, missing policy, fuzzy review |
| 5 | Dates & transformation | transform.py, visualize.py | figures/, visualization_notes.md | months, median table, YoY, the 6 figures |
| 6 | Validation & publishing | validate.py, pipeline.py, utils/, config.yaml | validation_report.md, README, schedule.md, data_dictionary.csv, final dataset | 8+ checks, logging, one-command run |

## Suggested order (vertical slice first)
1. Week 1: everyone agrees on config.yaml + interfaces (each module = function taking/returning a DataFrame + writing its report). Get the twist and deadlines.
2. Then a thin end-to-end slice on ONE commodity (wheat flour): each role fills its stub minimally.
3. Widen to all commodities, harden cleaning/validation, produce all reports and figures.
4. Rehearse defense: raw hash check, offline one-command run, trace 3 random rows.

## Git rules
- Each member commits their own module regularly (PDF flags a single bulk commit as a red flag).
- Never edit data/raw by hand; raw files have dated names and are hashed in MANIFEST.csv.
