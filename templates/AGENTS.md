# AGENTS.md: research project instructions (sample)

<!-- AGENTS.md is the shared format read by many AI coding agents (Codex, Cursor, Gemini CLI and
     others). Claude Code reads CLAUDE.md, so keep the details here and put "@AGENTS.md" in your
     CLAUDE.md to use one set of instructions for every tool. Sample from the USM workshop
     "Claude for Biomedical Research", 29 Dec 2026. -->

## Project

- Title: Fill in
- Study design: Fill in
- Main outcome and exposure: Fill in

## Setup

- R 4.4 or later with `renv`. Run `renv::restore()` before any analysis.
- Run the whole analysis with `Rscript analysis/run_all.R`.

## Rules for agents

- `data/raw/` is read only. Data is simulated or de-identified; never add identifiable data to the repository.
- Keep scripts small and numbered in run order (`01_clean.R`, `02_describe.R`, `03_model.R`).
- After changing code, run it and confirm it finishes without errors before reporting success.
- Report effect sizes with 95% confidence intervals. Check and report model assumptions.
- Do not invent citations or numbers. Mark anything unverified with `TODO: verify`.
- Explain each change in plain language in your summary, for a reader who is a clinician, not a programmer.
