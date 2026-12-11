# Step 4: Verify and review

*Checkpoint file. Made with `/step4-review` in a new session, graded against `EVALUATION.md`, without the drafting session's
context. The draft was not edited. The human decides which corrections to apply.*

## 1. Number check

Every number in `03_draft.md` and `03_figure.svg` was compared with `01_facts.md` and `data/`.

| Where | Number in the draft | Fact row | Result |
|---|---|---|---|
| Abstract, Results, Table 1 | 54,006 (49,587 to 59,496) | incidence 2023 count | MATCH |
| Abstract, Results, Table 1 | 22,782 (19,315 to 26,773) | deaths 2023 count | MATCH |
| Abstract, Results, Table 1 | 592,788 (512,051 to 682,223) | DALYs 2023 count | MATCH |
| Abstract | fell by 31.0% (26.3 to 35.0) | change incidence ASR: -31.0 (-35.0 to -26.3) | MATCH in value; UI written as positive numbers, unlike Results and Table 1 (see C1) |
| Abstract | DALY rate fell by 44.0% (27.6 to 55.8) | change DALYs ASR: -44.0 (-55.8 to -27.6) | MATCH in value; same sign style issue (C1) |
| Abstract, Results, Table 1 | 128.3% (116.8 to 143.5) | change incidence count | MATCH |
| Results, Table 1 | 486,673 (467,442 to 505,893) | prevalence 2023 count | MATCH |
| Results | 248.7 (225.4 to 277.1); 171.7 (158.2 to 187.9) | incidence ASR 1990, 2023 | MATCH |
| Results | 175.4 (160.8 to 192.7) | incidence ASR 2015 | MATCH |
| Results, Table 1 | 178.1% (168.9 to 188.5) | change prevalence count | MATCH |
| Results | 11.9% (10.0 to 13.9) | deaths, percent of all deaths | MATCH |
| Results | 46.8% (28.8 to 58.7); 150.1 (119.2 to 188.5); 79.9 (66.8 to 94.7); 100.0% (55.8 to 168.6) | deaths change ASR; deaths ASR 1990, 2023; deaths change count | MATCH |
| Results | 7.0% (6.1 to 8.1) | DALYs, percent of all DALYs | MATCH |
| Results, Table 1 | 500,497 (426,230 to 580,748); 92,291 (65,928 to 116,253) | YLLs and YLDs 2023 counts | MATCH |
| Results | 3,305.7 per 100,000 in 1990 | DALYs ASR 1990: 3,305.7 (2,661.5 to 4,061.4) | MATCH in value; **UI missing** (C2) |
| Results, Table 1 | 1,850.5 (1,593.5 to 2,124.6); 94.6% (55.6 to 152.3) | DALYs ASR 2023; change DALYs count | MATCH |
| Results, Discussion | 116,651 (98,760 to 133,781); 607.1 (514.0 to 696.3) | DALYs 15 to 49 count and rate | MATCH |
| Results, Discussion | 256,989 (218,333 to 298,969); 4,584.6 (3,895.0 to 5,333.5) | DALYs 50 to 69 count and rate | MATCH |
| Table 1 | prevalence ASR 1,450.2 (1,392.9 to 1,508.9); YLL ASR 1,572.9; YLD ASR 277.7, with UIs | 2023 file | MATCH |
| Table 1 | -8.0 (-11.6 to -4.3) and the other three ASR changes | change file | MATCH |
| Figure 1 | 24 ASR points with UI bands, 1990 to 2023 | trend file | MATCH (all 24 points and bands drawn from the trend file) |

**Result:** 0 MISMATCH. 1 number lacks its UI (C2), and 2 UIs use a different sign style (C1). No
new number was calculated.

## 2. Reference check

| Citation | Sentence it supports | In `02_references.md` | Result |
|---|---|---|---|
| [1,2] | Stroke is among the leading causes of death and DALYs worldwide | VERIFIED | SUPPORTED: both GBD 2023 papers rank stroke among the top causes |
| [3] | Global fall in incidence slowed since 2015; rises in southeast Asia and under 70s | VERIFIED | SUPPORTED, but it is a GBD 2021 paper (C3) |
| [4] | Stroke is the third leading cause of death in Malaysia; risk factors more common | VERIFIED | SUPPORTED, but the ranking comes from GBD 2019 in a 2022 letter (C4) |
| [5] | Rising incidence under 65; falling 28-day mortality, 2008 to 2016 | VERIFIED | SUPPORTED |
| [6] | Families carry much of the long-term care | VERIFIED | SUPPORTED: qualitative study of 13 caregivers in Kelantan; "much of" is a fair reading but not measured |
| [1,2,7] | GBD 2023 gives consistent estimates for Malaysia | VERIFIED, VERIFIED-SOURCE | SUPPORTED |
| [5] in Discussion | Better acute care may explain part of the fall in death rates | VERIFIED | CANNOT TELL: [5] shows falling 28-day mortality, not its cause; the sentence is hedged, which is right |
| [3], [4] in Discussion | Incidence ASR changed little after 2015 | VERIFIED | SUPPORTED for the global pattern; see C5 for the Malaysian claim |

**Result:** all 7 references are VERIFIED, none invented. 1 citation is CANNOT TELL but hedged.

## 3. Reviewer comments

### clinical-reviewer

1. The abstract conclusion "Each Malaysian faces a lower risk of stroke than in 1990" turns a
   population rate into an individual risk. Say "the age-standardised risk of stroke is lower".
2. The draft says nothing about stroke in young adults, although [5] reports the largest rise at ages
   35 to 39. One sentence in the Discussion would link it to the working-age burden.
3. "Better acute care may possibly explain" uses two hedges; "may explain" is enough.
4. The Discussion could name the main modifiable risks (blood pressure, diabetes) as possible drivers,
   with [4], without adding numbers.
5. The figure and table are clear and match the text.

### methods-reviewer

1. "Most of this fall happened before 2015 ... changed little after that" compares point estimates;
   GBD did not publish a 2015 to 2023 change for us, so the claim has no UI behind it (C5).
2. "YLLs make up most of the DALYs" is a comparison of two counts, not a published share. It is a fair
   reading of 500,497 against 92,291, but say "most DALYs came from YLLs" without implying a
   percentage.
3. The 1990 DALY ASR is given without its UI, against rule 1 (C2).
4. Working-age rates are crude rates within the band; the Methods say so, but the Results should too.
5. Reference [3] is from GBD 2021; say "an earlier GBD round" so readers do not mix rounds (C3).

## 4. Evaluation against EVALUATION.md

| Criterion | Grade | Evidence for a FAIL |
|---|---|---|
| 1.1 to 1.5 | PASS | |
| 1.6 | HUMAN | |
| 2.1 to 2.4 | PASS | |
| 2.5 | HUMAN | |
| 3.1 | FAIL | 1990 DALY ASR has no UI (C2) |
| 3.2, 3.3 | PASS | Abstract 154 words; main text 908 words; 1 table; 1 figure; 7 references |
| 3.4, 3.5 | PASS | |
| 3.6 | FAIL | "Changed little after 2015" has no published change or UI behind it (C5); the abstract turns a population rate into an individual risk (C6) |
| 3.7, 3.8 | PASS | |
| 3.9 | HUMAN | |

**Result:** 2 of the 17 criteria that an exact check or AI can grade FAIL; both are in the correction log, with the other review findings.

## 5. Correction log

| No. | Issue | Where | Proposed fix | Status |
|---|---|---|---|---|
| C1 | Percent falls written with positive UIs, unlike Results and Table 1 | Abstract | Write "-31.0% (-35.0 to -26.3)" and "-44.0% (-55.8 to -27.6)", or keep "fell by" and state the sign rule once | PROPOSED |
| C2 | 1990 DALY ASR has no UI | Results, DALYs | Add "(2,661.5 to 4,061.4)" | PROPOSED |
| C3 | GBD 2021 paper used next to GBD 2023 data | Introduction, Discussion | Add "in GBD 2021" after the claim from [3] | PROPOSED |
| C4 | "Third leading cause of death" comes from GBD 2019 figures | Introduction | Add "in 2019" | PROPOSED |
| C5 | "Changed little after 2015" has no published change behind it | Results, Discussion | Rewrite as "was 175.4 (160.8 to 192.7) in 2015 and 171.7 (158.2 to 187.9) in 2023, with overlapping UIs" | PROPOSED |
| C6 | Population rate described as individual risk | Abstract conclusion | "The age-standardised rate of stroke is lower than in 1990" | PROPOSED |
| C7 | Double hedge | Discussion | "may explain" | PROPOSED |
| C8 | Young adults not mentioned | Discussion | One sentence citing [5] | PROPOSED |

**Which corrections should I apply?** Reply with the numbers, for example "apply C1 to C7".
