# Burden vs. Research: Does Medical AI Research Follow Disease Burden?

![Dashboard preview](dashboard_preview.PNG)

**[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/nadia.azmi/viz/Book1_17959879270480/Dashboard1)**

## Question
Do the diseases that cost people the most healthy life years receive a proportional share of medical AI research?

## Key Findings
- Diarrheal Diseases: 32.68% of the burden but only 0.0031% of AI papers.
- Alzheimer's disease and other dementias: the opposite, 74.78% of AI papers vs. 16.63% of the burden.
- AI/ML papers across the 30 diseases grew ~10x between 2015 and 2023.


## Data
| Source | What | Period |
|---|---|---|
| [IHME GBD](https://www.healthdata.org/research-analysis/gbd) | DALYs by cause (Level 3, global, all ages, both sexes) | 2015–2023 |
| [PubMed](https://pubmed.ncbi.nlm.nih.gov/) via NCBI Entrez API | Yearly count of AI/ML papers per disease | 2015–2023 (queried on 27-11-2026) |

30 diseases: the top GBD causes by DALYs plus selected others.

## Method
1. **Clean GBD data** and select the diseases.
2. **Map each GBD cause to MeSH terms** manually (`data/raw/mapping.csv`). Parent terms are used so subtypes are included automatically.
3. **Count papers per disease per year** with a fixed AI/ML query (MeSH + title/abstract terms).
4. **Compute yearly shares** within the 30 diseases:
   `dalys_share = disease DALYs / total DALYs`, `papers_share = disease papers / total papers`
5. **Gap index:** `log2((dalys_share + eps) / (papers_share + eps))`, `eps = 0.001`.
   0 = balanced, +1 = burden is 2x the research share, -1 = research is 2x the burden share.

## Validation
- Manual review of 30 papers (3 diseases, 10 each): 70–80% were genuinely AI-focused; most false positives were technical/robotics papers with a secondary ML mention.

## Limitations
- Paper count is not research quality or impact; one paper can count under several diseases.
- GBD-to-MeSH mapping is approximate (two different classification systems).
- Keyword-based search can miss or over-include papers.
- Shares are relative to the 30 selected diseases, not global totals.
- A gap is not necessarily neglect: diseases differ in how suitable they are for AI.
- GBD values are model-based estimates.
- The research is limited with the availability of data, so it's not updated to 2026.


## Attribution
Burden data: Institute for Health Metrics and Evaluation (IHME), Global Burden of Disease. Publication data: NCBI PubMed.

## Author
Nadia Azmi Barakat · https://www.linkedin.com/in/nadia-azmi-366a14166/
