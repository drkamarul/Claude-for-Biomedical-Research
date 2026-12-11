# Step 1: Scope and facts

*Checkpoint file. Made with `/step1-facts` from the files in `data/`. Check it before step 2.*

## Scope

- **Research question:** How have the incidence and burden of stroke in Malaysia changed from 1990 to 2023, according to GBD 2023 estimates, and what does the burden mean for the community and the economy?
- **Format:** brief communication (about 1,000 words, one table, one figure, no more than 10 references).
- **Three key messages (from the data only):**
  1. Age-standardised rates of stroke incidence, deaths and DALYs fell from 1990 to 2023.
  2. Counts rose over the same period, so more people in Malaysia have a stroke, live with one or die from one each year.
  3. Many healthy years are lost at working age: 116,651 DALYs at ages 15 to 49 and 256,989 at ages 50 to 69 in 2023.

## Fact sheet

### Incidence (new strokes), 1990 to 2023

Source: `data/gbd2023_stroke_malaysia_trend.csv`, rows where measure = incidence.

| Year | ASR per 100,000 (95% UI) | Count, all ages (95% UI) |
|---|---|---|
| 1990 | 248.7 (225.4 to 277.1) | 23,660 (21,486 to 26,316) |
| 1995 | 234.7 (213.0 to 261.7) | 26,613 (24,570 to 29,757) |
| 2000 | 217.2 (198.4 to 240.6) | 29,264 (26,801 to 32,247) |
| 2005 | 207.5 (188.9 to 230.8) | 33,621 (30,799 to 37,453) |
| 2010 | 198.3 (182.2 to 216.9) | 39,352 (36,215 to 43,370) |
| 2015 | 175.4 (160.8 to 192.7) | 42,505 (39,072 to 46,756) |
| 2020 | 171.6 (156.9 to 187.7) | 49,543 (45,240 to 54,546) |
| 2023 | 171.7 (158.2 to 187.9) | 54,006 (49,587 to 59,496) |

### Deaths, 1990 to 2023

Source: `data/gbd2023_stroke_malaysia_trend.csv`, rows where measure = deaths.

| Year | ASR per 100,000 (95% UI) | Count, all ages (95% UI) |
|---|---|---|
| 1990 | 150.1 (119.2 to 188.5) | 11,391 (8,924 to 14,274) |
| 1995 | 140.5 (114.8 to 173.1) | 12,599 (10,329 to 15,470) |
| 2000 | 127.8 (109.2 to 149.0) | 13,786 (11,856 to 15,905) |
| 2005 | 106.2 (92.6 to 119.2) | 13,710 (12,012 to 15,282) |
| 2010 | 95.3 (84.0 to 107.4) | 15,823 (13,987 to 17,700) |
| 2015 | 90.3 (79.7 to 100.0) | 19,071 (17,015 to 21,198) |
| 2020 | 79.3 (69.2 to 88.7) | 20,540 (17,998 to 22,759) |
| 2023 | 79.9 (66.8 to 94.7) | 22,782 (19,315 to 26,773) |

### DALYs, 1990 to 2023

Source: `data/gbd2023_stroke_malaysia_trend.csv`, rows where measure = dalys.

| Year | ASR per 100,000 (95% UI) | Count, all ages (95% UI) |
|---|---|---|
| 1990 | 3305.7 (2661.5 to 4061.4) | 304,554 (242,951 to 368,978) |
| 1995 | 3067.5 (2549.9 to 3660.4) | 336,767 (279,534 to 404,433) |
| 2000 | 2800.8 (2438.3 to 3189.1) | 372,895 (325,249 to 423,596) |
| 2005 | 2327.6 (2066.3 to 2582.1) | 376,161 (334,231 to 417,496) |
| 2010 | 2157.2 (1926.3 to 2409.8) | 434,211 (389,104 to 485,848) |
| 2015 | 2093.6 (1884.5 to 2301.4) | 518,328 (466,181 to 570,592) |
| 2020 | 1865.7 (1662.9 to 2051.4) | 549,347 (489,050 to 604,556) |
| 2023 | 1850.5 (1593.5 to 2124.6) | 592,788 (512,051 to 682,223) |

### Other 2023 values

Source: `data/gbd2023_stroke_malaysia_2023.csv`.

| Measure | Age group | Metric | Value (95% UI) |
|---|---|---|---|
| prevalence | all ages | count | 486,673 (467,442 to 505,893) |
| prevalence | age-standardised | rate_per_100k | 1450.2 (1392.9 to 1508.9) |
| incidence | all ages | count | 54,006 (49,587 to 59,496) |
| deaths | all ages | count | 22,782 (19,315 to 26,773) |
| deaths | all ages | percent_of_all_deaths | 11.9 (10.0 to 13.9) |
| dalys | all ages | count | 592,788 (512,051 to 682,223) |
| dalys | all ages | percent_of_all_dalys | 7.0 (6.1 to 8.1) |
| ylls | all ages | count | 500,497 (426,230 to 580,748) |
| ylls | age-standardised | rate_per_100k | 1572.9 (1344.0 to 1828.4) |
| ylds | all ages | count | 92,291 (65,928 to 116,253) |
| ylds | age-standardised | rate_per_100k | 277.7 (199.3 to 350.2) |

## Published changes, 1990 to 2023

Source: `data/gbd2023_stroke_malaysia_change_1990_2023.csv`. These are GBD's own published values; we calculate none.

| Measure | Basis | % change (95% UI) | Direction |
|---|---|---|---|
| incidence | count | 128.3 (116.8 to 143.5) | rising |
| incidence | age-standardised rate | -31.0 (-35.0 to -26.3) | falling |
| prevalence | count | 178.1 (168.9 to 188.5) | rising |
| prevalence | age-standardised rate | -8.0 (-11.6 to -4.3) | falling |
| deaths | count | 100.0 (55.8 to 168.6) | rising |
| deaths | age-standardised rate | -46.8 (-58.7 to -28.8) | falling |
| dalys | count | 94.6 (55.6 to 152.3) | rising |
| dalys | age-standardised rate | -44.0 (-55.8 to -27.6) | falling |

Every UI excludes zero, so every direction is established.

## Working-age burden, 2023

Source: `data/gbd2023_stroke_malaysia_2023.csv`. Rates are crude rates within the age band, not age-standardised.

| Age group | DALYs, count (95% UI) | DALYs per 100,000 in the band (95% UI) |
|---|---|---|
| 15 to 49 years | 116,651 (98,760 to 133,781) | 607.1 (514.0 to 696.3) |
| 50 to 69 years | 256,989 (218,333 to 298,969) | 4584.6 (3895.0 to 5333.5) |

## Gaps

- **Cost of care and lost productivity in ringgit:** not in the data, and out of scope. The economic impact is shown only through DALYs, YLLs, YLDs and working-age DALYs.
- **Stroke types** (ischaemic stroke, intracerebral haemorrhage, subarachnoid haemorrhage): not extracted.
- **Sex and state breakdowns:** not extracted.
- **Share of all DALYs at ages 15 to 69:** would need a new calculation, so we do not state one. We report the two counts only.
- **Change from 2015 to 2023:** GBD's published change covers 1990 to 2023 only.

## Summary

Age-standardised rates of stroke incidence, deaths and DALYs in Malaysia fell from 1990 to 2023, while counts rose.
In 2023 there were an estimated 54,006 new strokes, 22,782 deaths and 592,788 DALYs from stroke.
Many of those DALYs fall at working age (15 to 69 years); costs are out of scope.
