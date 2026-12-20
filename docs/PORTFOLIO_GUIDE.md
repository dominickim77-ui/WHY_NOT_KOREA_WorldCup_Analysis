# WHY NOT KOREA? — Portfolio & Technical Guide
**데이터 저널리즘 · 2002–2022 FIFA 남자 월드컵 · 2026-12-20 문서 정리**

## 1. 프로젝트 목적 / Purpose

월드컵에서 대한민국의 성적을 주요 대표팀과 비교하고, 기사에 들어간 수치를 재현 가능한 근거에 연결한다. 단순한 차트 생성보다 수치 정의, 데이터 출처, 검증과 수정 이력을 함께 남기는 데 초점을 둔다.

This project demonstrates a traceable editorial workflow: inspect a fixed sports dataset, compute comparable statistics, visualize results, compare article claims against evidence, and preserve original and revised texts. It is an educational data journalism project, not a live sports service or predictive model.

## 2. 시스템 구조 / System architecture

```mermaid
flowchart TB
    subgraph INPUT["Source files"]
        A["matches.csv"]
        B["tournaments.csv and tournament_standings.csv"]
        C["independent_scores.csv"]
        K["korea_positions.csv"]
    end
    subgraph ANALYSIS["Python analysis"]
        V["analyze.py: scope, keys, scores and assertions"]
        X["Two team-perspectives per match"]
        G["Team-edition and country aggregation"]
    end
    A --> V
    B --> V
    C --> V
    K --> G
    V --> X --> G
    G --> D["Derived CSV summaries"]
    G --> E["8 published chart PNGs"]
    D --> R["rag_qa.py: keyword retrieval and extractive answer"]
    D --> F["article_factcheck.py: claim checks"]
    H["2 original articles"] --> F
    F --> J["Saved verification reports"]
    R --> J
    H --> W["worldcup_review_app.py"]
    L["2 revised articles"] --> W
    J --> W
    E --> W
    D --> W
```

The Streamlit app reads saved content. It does **not** rerun the analysis or automatically generate revised articles. Retrieval constructs an answer from structured CSV data, not a vector search or external LLM.

## 3. 데이터 모델 / Logical ERD

```mermaid
erDiagram
    TOURNAMENT ||--o{ MATCH : contains
    TOURNAMENT ||--o{ STANDING : records
    MATCH ||--|{ TEAM_MATCH_VIEW : expanded_into
    TEAM_MATCH_VIEW }o--|| TEAM_EDITION : aggregates_into
    TEAM_EDITION }o--|| COUNTRY_SUMMARY : aggregates_into
    TEAM_EDITION ||--o| KOREA_EDITION : subset
    KOREA_EDITION ||--|| KOREA_POSITION : joins_on_year
    COUNTRY_SUMMARY ||--o| TOP10_COMPARISON : selected
    TOURNAMENT {
        string tournament_id PK
        int year
        string winner
    }
    MATCH {
        string match_id PK
        string tournament_id FK
        string home_team_code
        string away_team_code
        int home_team_score
        int away_team_score
        int penalty_shootout
    }
    STANDING {
        string tournament_id FK
        string team_code
        int position
    }
    TEAM_MATCH_VIEW {
        string match
        string code
        int year
        int gf
        int ga
        boolean shootout_win
    }
    TEAM_EDITION {
        int year
        string code
        int games
        int wins
        int draws
        int losses
        int gf
        int ga
    }
    COUNTRY_SUMMARY {
        string code PK
        int games
        float win_rate
        float scored
        float conceded
    }
    KOREA_EDITION {
        int year PK
        string code
        int position
    }
    KOREA_POSITION {
        int year PK
        int position
    }
    TOP10_COMPARISON {
        string code PK
        int selection_order
        string label
    }
```

This is a **logical data model**, not a deployed relational database or SQL migration. The data source is CSV; team-match views and team-edition aggregates are in-memory pandas DataFrames. Logical keys: `(match, code)` for team-match rows and `(year, code)` for team-edition rows. The standings source contains selected final positions, not a complete 32-team ranking table. The independent score excerpt is a separate cross-check, not a foreign-key join.

| Layer | Grain during analysis | Example |
|---|---|---|
| Source tournament | One tournament | Six editions in scope |
| Source match | One game | 384 matches in scope; 768 team-match perspectives |
| Team edition | One team in one tournament | 192 rows |
| Country summary | One national team across the selected editions | 62 rows |
| Top-10 comparison | One selected team | 11 rows (top 10 plus Korea) |
| Korea edition | One Korean team record per tournament | 6 rows |

Raw source CSVs cover a wider range than 2002–2022. See [provenance](../data/provenance.json), [data inventory](../data/README.md) and [analysis code](../analyze.py).

## 4. 편집 검증 절차 / Editorial workflow

```mermaid
flowchart TD
    A["Preserve article originals"] --> B["Identify claims"]
    B --> C["Locate relevant data and metric definition"]
    C --> D{"Evidence sufficient?"}
    D -- No --> H["HOLD: cannot verify"]
    D -- Yes --> E{"Matches data?"}
    E -- No --> F["FAIL: correct or omit"]
    E -- Yes --> G{"Causal or interpretive wording?"}
    G -- Yes --> I["REVIEW: editorial judgment"]
    G -- No --> P["PASS: supported"]
    H --> J["Document reason and evidence"]
    F --> J
    I --> J
    P --> J
    J --> K["Human-reviewed revised article"]
    K --> L["Saved comparison and verification report"]
```

| Original checks | PASS | FAIL | HOLD | REVIEW | Total |
|---|---:|---:|---:|---:|---:|
| Original articles | 32 | 4 | 4 | 1 | 41 |
| Revised articles | 37 | 0 | 0 | 0 | 37 |

The two rows represent different claim sets, not a conversion of all 41 original claims into 41 passes. Unsupported claims may be omitted. The original report is retained. See [sentence comparison](../reports/article_revision_2026-11-11/sentence_comparison.md) and [verification JSON](../reports/article_revision_2026-11-11/verification.json).

## 5. UI 구성 / Local editorial desk

**Conceptual wireframe (not a screenshot)**, based on the existing Streamlit controls:

```text
+-----------------------------------------------------------------------+
| WHY NOT KOREA — 월드컵 기록으로 읽는 한국 축구                          |
| DATA JOURNALISM / EDITORIAL REVIEW                                     |
+-------------------+---------------------------------------------------+
| 기사 검토 데스크  | 기사 읽기 | 수정 전후 | 그래프 8개 | 팩트체크 | 출처 |
| (Sidebar)         +---------------------------------------------------+
| ( ) 기사 1        | Selected tab                                      |
| ( ) 기사 2        |                                                   |
|                   | Original / Revised switch                         |
| Read-only notice  | Article text and charts                            |
|                   | Markdown download                                 |
+-------------------+---------------------------------------------------+
```

```mermaid
flowchart TD
    A["Local Streamlit desk"] --> B["Select article 1 or 2"]
    B --> C["Read article: original or revised"]
    B --> D["Side-by-side comparison"]
    B --> E["Eight analysis charts"]
    B --> F["Fact-check counts and report"]
    B --> G["Reports and data provenance"]
    C --> H["Download selected Markdown"]
```

The existing chart interpretations are preserved in the README. The [retrieval result screenshot](rag_evidence/supported.png) shows actual stored retrieval evidence rendered as HTML, not the Streamlit interface.

## 6. 실행과 검증 / Run and verify

- Local editorial app: see the [README](../README.md) for Windows and macOS/Linux instructions.
- Standard-library unit tests (no credentials needed):

```bash
python -B -m unittest discover -s scripts -p 'test_*.py' -v
```

- Recompute in memory without overwriting committed CSVs or charts after installing `requirements.txt`:

```bash
python -c "import analyze; c, t, k, ch, g, l, a, m = analyze.analyze(); print(len(m)//2, len(a), len(c))"
```

Expected output: `384 192 62`. To regenerate CSVs and charts intentionally, use `python analyze.py` in a separate working copy and review the diff. The app is intended for local, read-only review; public hosting and its access controls are outside the current scope.

## 2026-12-20 검증 / Verification

Baseline: [f5e40c3](https://github.com/dominickim77-ui/WHY_NOT_KOREA_WorldCup_Analysis/commit/f5e40c35cb00fd3f770a1db83926b0cd52d251ec). Fresh local checkout on macOS, Python 3.12.10; existing pinned requirements installed into an isolated environment.

| Check performed | Result |
|---|---|
| RAG unit tests | 5/5 passed |
| Article fact-check unit tests | 4/4 passed |
| In-memory analysis assertions, including 384-score cross-check | Passed; 384 matches, 192 team editions, 62 teams |
| Korea totals recomputed | 24 games, 7 wins, 6 draws, 11 losses, 28 GF, 35 GA |
| Recorded CSV SHA-256 values, using specified normalization | 5/5 matched |
| Original and revised article SHA-256, CRLF-to-LF | 4/4 matched |
| Streamlit AppTest: initial article and switching to second | 5 tabs; no reported errors or exceptions |

**Limitations:** These checks verify the repository snapshot and internal consistency, not current external source accuracy. Revised-article counts are the existing saved verification report, not a newly generated claim-by-claim review. AppTest is programmatic widget execution, not browser screenshot or visual layout review. Existing charts, data, source code, and articles were not regenerated or rewritten.

## 7. Scope and next steps

- Fixed historical window: men's World Cup finals, 2002–2022 (no 2026 data).
- Shootout wins are counted separately; goals exclude shootout penalties.
- Comparison and correlations are descriptive, not evidence of causation or a prediction model.
- Keep source attribution, original articles, and verification artifacts with all future data changes.
- Future work candidates: a project-specific public-data/redistribution review, cross-platform CI, visual regression tests and a separately scoped hosted demo.
- No new repository-wide software license is asserted by this documentation. See dataset-specific provenance, and verify permissions before reuse or redistribution.
