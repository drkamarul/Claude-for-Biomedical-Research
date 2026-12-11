---
name: step3-draft
description: Step 3 of the brief communication workflow. Draft the brief communication and its trend figure using only the checked facts and references.
disable-model-invocation: true
---

# Step 3: Draft

Based on Phases 4 to 5 of the model paper's protocol (style sheet and drafting with evidence
qualification rules).

## Do this

1. Read `AGENTS.md` (rules, style sheet and format), step 3 of `WORKFLOW.md`, the step 3 criteria in
   `EVALUATION.md`, `output/01_facts.md` and `output/02_references.md`.
2. Write `output/03_draft.md` in the brief communication format from `AGENTS.md`:
   - **Introduction:** why stroke matters in Malaysia, using VERIFIED references only.
   - **Methods:** GBD 2023 estimates for Malaysia, 1990 to 2023; measures used; age-standardised
     rates for trends and counts for absolute burden; 95% UIs.
   - **Results:** incidence and prevalence; deaths and DALYs; the published 1990 to 2023 changes;
     working-age DALYs.
   - **Discussion:** what the trends mean for the community and the economy through DALYs, YLLs,
     YLDs and working-age burden; possible explanations, worded as such; limitations of GBD
     estimates; one-sentence conclusion.
   - **Table 1:** 2023 counts and age-standardised rates with 95% UIs, and the 1990 to 2023 change.
   - **AI-use statement:** what the AI system did in each step and what the human checked.
   - **References:** numbered in order of first citation, copied exactly from `02_references.md`.
3. Write `output/03_figure.svg` yourself as plain SVG text (no code to run): age-standardised
   incidence, death and DALY rates per 100,000 from 1990 to 2023, from
   `data/gbd2023_stroke_malaysia_trend.csv`, with UI bands, labelled axes and a legend. Use two
   panels, because DALY rates are about ten times larger than the others.
4. Every number in the draft must appear in `output/01_facts.md`. Tag each number with its fact
   row in a comment, like `<!-- F: incidence 2023 count -->`, so that step 4 can check it.
5. Check the draft against the step 3 criteria in `EVALUATION.md` and fix anything that fails.
6. Report the word counts of the abstract and the main text, then stop.
