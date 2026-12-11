# AGENTS.md: brief communication on stroke in Malaysia

Instructions for any AI assistant (Claude, or another tool) working in this folder. This folder is a
practice project from the USM workshop "Claude for Biomedical Research" (29 December 2026). We write a
short journal article, a **brief communication**, in four steps.

- **Topic:** The trend of stroke incidence and burden in Malaysia, based on GBD 2023 estimates.
- **Content:** incidence and burden of stroke, the trends of both from 1990 to 2023, and the impact
  of stroke on the community and the economy, shown through DALYs (healthy years lost), including
  DALYs at working age. Do not estimate or discuss money costs.
- **How we work:** `WORKFLOW.md` describes the four steps. `EVALUATION.md` says what a good output
  looks like at each step. Read the matching section of each before you start a step.
- **Model paper:** Green, Sampson and Finlay, *Br J Dermatol* 2026;195:910-919
  (doi:10.1093/bjd/ljag260), in `model-paper/`. Its File S2 describes the 12-phase protocol that this
  4-step workflow shortens.

## Files

| Step | Reads | Writes |
|---|---|---|
| 1. Scope and facts | `data/` | `output/01_facts.md` |
| 2. Evidence and references | `output/01_facts.md` | `output/02_references.md` |
| 3. Draft | `output/01_facts.md`, `output/02_references.md` | `output/03_draft.md`, `output/03_figure.svg` |
| 4. Verify and review | all of the above, `EVALUATION.md` | `output/04_review.md` |

Stop after each step and wait for the human to check the file. Ready-made outputs are in `checkpoints/`.

## Rules (always follow)

1. **Numbers come only from `data/`.** Every number in any output must match a row in a CSV in
   `data/`, with its 95% uncertainty interval (UI). Never calculate a new percentage, ratio or
   annual rate of change; GBD publishes the ones you may use in
   `data/gbd2023_stroke_malaysia_change_1990_2023.csv`.
2. **References come only from `output/02_references.md`.** Cite only entries marked VERIFIED.
   Never invent a reference, a PMID, a DOI or a quotation. If PubMed cannot confirm a paper, mark it
   NOT FOUND and leave it out.
3. **Say what a change means, not more.** A change whose UI includes zero has no established
   direction. Describe trends as rising, falling or stable. Reasons for a trend are possible
   explanations and must be worded as such.
4. **Age-standardised rates for trends, counts for the size of the problem.** Always say which one
   you are reporting.
5. **No patient data.** This project uses published, aggregated GBD estimates only.
6. **Label AI work honestly.** Use phrases such as "AI-assisted literature search" and "the AI system
   drafted". A human checks and approves every output.

## Style sheet

- British English (standardised, haemorrhage, programme). Short sentences.
- Write "age-standardised rate per 100,000" in full the first time, then "ASR".
- Numbers: 54,006 (95% UI 49,587 to 59,496). One decimal place for rates and percentages.
- Use "stroke" for all stroke types together, as GBD does. Use "Malaysia", not "the country".
- Hedging: "estimates show" for GBD results; "may" or "possibly" for explanations.

## Brief communication format

Title (no more than 20 words); abstract of about 150 words; main text of about 1,000 words with the
headings Introduction, Methods, Results and Discussion; one table; one figure; no more than 10
references in Vancouver style; an AI-use statement at the end.
