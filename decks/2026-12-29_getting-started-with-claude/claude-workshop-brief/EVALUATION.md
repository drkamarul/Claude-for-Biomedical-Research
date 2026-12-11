# EVALUATION.md: what a good output looks like

Pass criteria for each step. `/step4-review` grades the outputs against this file, and you can use it
to check any step yourself. Each criterion says who can check it: **exact** (a check with one right
answer, such as matching a number to the CSV), **AI** (a model judging against the words here) or
**human** (you).

An output passes a step when every criterion is PASS. A FAIL goes into the correction log in step 4.

## Step 1: `output/01_facts.md`

| No. | Criterion | Checked by |
|---|---|---|
| 1.1 | Every number matches a row in a CSV in `data/` | exact |
| 1.2 | Every number has its 95% UI and says whether it is a count or an age-standardised rate | exact |
| 1.3 | No new percentage, ratio or rate of change is calculated | exact |
| 1.4 | Each published change says rising, falling or direction uncertain, correctly from its UI | exact |
| 1.5 | Costs are listed under Gaps, not estimated | AI |
| 1.6 | The research question and key messages follow from the data alone | human |

## Step 2: `output/02_references.md`

| No. | Criterion | Checked by |
|---|---|---|
| 2.1 | No more than 8 papers, plus the IHME data source | exact |
| 2.2 | Every VERIFIED row has a PMID that PubMed returns, with matching title, journal, year and DOI | exact |
| 2.3 | No NOT FOUND or RETRACTED paper is planned for use | exact |
| 2.4 | No cost-of-illness studies | AI |
| 2.5 | At least one DOI opened by a person and confirmed | human |

## Step 3: `output/03_draft.md` and `output/03_figure.svg`

| No. | Criterion | Checked by |
|---|---|---|
| 3.1 | Every number in the text, table and figure appears in `output/01_facts.md`, with its UI | exact |
| 3.2 | Every citation is VERIFIED in `output/02_references.md` | exact |
| 3.3 | Title no more than 20 words; abstract about 150 words; main text about 1,000 words; 1 table; 1 figure; no more than 10 references | exact |
| 3.4 | Trends use age-standardised rates; size uses counts; each says which | AI |
| 3.5 | No trend is called a rise or fall when its UI includes zero | exact |
| 3.6 | Explanations are hedged ("may", "possibly"); no causal claims from GBD estimates | AI |
| 3.7 | Impact on the community and the economy is shown through DALYs, YLLs, YLDs and working-age DALYs, with no money figures | AI |
| 3.8 | British English and the style sheet in `AGENTS.md` | AI |
| 3.9 | The AI-use statement says what the AI did and what the human checked | human |

## Step 4: `output/04_review.md`

| No. | Criterion | Checked by |
|---|---|---|
| 4.1 | Every number in the draft and figure is listed as MATCH or MISMATCH | exact |
| 4.2 | Every citation is marked SUPPORTED, NOT SUPPORTED or CANNOT TELL | AI |
| 4.3 | Both reviewer subagents ran, with no more than 5 comments each | exact |
| 4.4 | Each criterion in steps 1 to 3 is graded PASS or FAIL | AI |
| 4.5 | Every FAIL and accepted comment is in the correction log as PROPOSED; the draft is not edited | exact |
| 4.6 | A human decides which corrections to apply | human |

## Run it more than once

An evaluation means more when it is repeated. Run step 4 two or three times in new sessions. If the
grades differ between runs, the criterion needs clearer words, or the draft sits on the border.
