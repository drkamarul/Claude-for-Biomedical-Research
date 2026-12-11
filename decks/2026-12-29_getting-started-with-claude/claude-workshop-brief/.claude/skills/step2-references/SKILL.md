---
name: step2-references
description: Step 2 of the brief communication workflow. Find a few supporting papers with the PubMed connector and verify every reference before any drafting.
disable-model-invocation: true
---

# Step 2: Evidence and references

Based on Phases 3 to 3.5 of the model paper's protocol (deep research and the pre-draft reference
registry). The model paper's authors still found wrong references at the end (Files S2 and S3), so
this step checks each one *before* drafting.

## Do this

1. Read `output/01_facts.md`, step 2 of `WORKFLOW.md` and the step 2 criteria in `EVALUATION.md`.
2. Use the PubMed connector to find no more than 8 papers that the brief needs:
   - the GBD 2023 papers that the estimates come from (causes of death; diseases, injuries and risk
     factors);
   - the most recent GBD paper on the global burden of stroke;
   - studies of stroke incidence, trends or burden in Malaysia;
   - one study on the impact of stroke on families or caregivers in Malaysia.
   Do not search for cost-of-illness studies.
3. For each paper, look up its PMID in PubMed and confirm the title, first author or group, journal,
   year, volume, pages and DOI. Then write `output/02_references.md` as a table with these columns:
   number, status, PMID, DOI, citation (Vancouver), what we will use it for.
   - **VERIFIED:** PubMed returns the record and every detail matches.
   - **NOT FOUND:** PubMed has no such record, or the details do not match. Do not use it.
   - **RETRACTED:** PubMed shows a retraction notice. Do not use it.
4. Add the IHME data source citation (GBD 2023, from `data/README.md`) as the last row, marked
   VERIFIED-SOURCE.
5. Check the table against the step 2 criteria in `EVALUATION.md`.
6. Stop and wait for me to check the table. I will open at least one DOI myself.
