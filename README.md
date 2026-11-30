# Burden vs. Research: Does Medical AI Research Follow Disease Burden?

![Dashboard preview](docs/dashboard_preview.png)

**[View the interactive dashboard on Tableau Public](PUT_LINK_HERE)**

## Question
Do the diseases that cost people the most healthy life years receive a proportional share of medical AI research?

## Key Findings
- [Disease X]: [N]% of the burden but only [M]% of AI papers.
- [Disease Y]: the opposite, [N]% of AI papers vs. [M]% of the burden.
- AI/ML papers across the 29 diseases grew ~10x between 2015 and 2023.
- The gap [widened / stayed stable] over time.

## Data
| Source | What | Period |
|---|---|---|
| [IHME GBD](https://www.healthdata.org/research-analysis/gbd) | DALYs by cause (Level 3, global, all ages, both sexes) | 2015–2023 |
| [PubMed](https://pubmed.ncbi.nlm.nih.gov/) via NCBI Entrez API | Yearly count of AI/ML papers per disease | 2015–2023 (queried on [DATE]) |

29 diseases: the top GBD causes by DALYs plus selected others. COVID-19 is included from 2020 only.

## Method
1. **Clean GBD data** and select the diseases (`notebooks/01_gbd_cleaning`).
2. **Map each GBD cause to MeSH terms** manually (`data/raw/mapping.csv`). Parent terms are used so subtypes are included automatically.
3. **Count papers per disease per year** with a fixed AI/ML query (MeSH + title/abstract terms) (`notebooks/02_pubmed_collection`).
4. **Compute yearly shares** within the 29 diseases:
   `dalys_share = disease DALYs / total DALYs`, `papers_share = disease papers / total papers`
5. **Gap index:** `log2((dalys_share + eps) / (papers_share + eps))`, `eps = 0.001`.
   0 = balanced, +1 = burden is 2x the research share, -1 = research is 2x the burden share.

## Validation
- Manual review of 30 papers (3 diseases, 10 each): 70–80% were genuinely AI-focused; most false positives were technical/robotics papers with a secondary ML mention.
- Sensitivity checks: [narrow query (title only), without COVID-19, different eps values]. Result: [top neglected diseases stayed the same / changed].

## Limitations
- Paper count is not research quality or impact; one paper can count under several diseases.
- GBD-to-MeSH mapping is approximate (two different classification systems).
- Keyword-based search can miss or over-include papers; recent papers (2023) may be under-indexed.
- Shares are relative to the 29 selected diseases, not global totals.
- A gap is not necessarily neglect: diseases differ in how suitable they are for AI.
- GBD values are model-based estimates.

## Repository Structure
```
├── data/raw/          # mapping.csv, papers_raw.csv
├── data/processed/    # final.csv (used in Tableau)
├── notebooks/         # cleaning, collection, analysis
└── docs/              # dashboard preview
```

## Run It
```bash
pip install -r requirements.txt
export ENTREZ_EMAIL="your_email@example.com"
```
Then run the notebooks in order.

## Attribution
Burden data: Institute for Health Metrics and Evaluation (IHME), Global Burden of Disease. Publication data: NCBI PubMed.

## Author
[Your name] · [LinkedIn link]
