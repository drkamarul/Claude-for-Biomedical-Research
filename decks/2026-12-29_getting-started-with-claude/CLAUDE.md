# CLAUDE.md

@AGENTS.md

## Notes for Claude Code

- Read `AGENTS.md` above and `PLAN.md` first. `PLAN.md` has the slide-by-slide contents and the
  13 follow-along steps; `AGENTS.md` has the rules.
- `claude-workshop-brief/` is the participants' folder, with its own `AGENTS.md` and `CLAUDE.md` for the
  brief. Do not apply its rules to the deck. After changing it, rebuild
  `website/materials/getting-started/claude-workshop-brief.zip`.
- KIM said go on 11 December 2026. Render with `quarto render getting-started.qmd`; the PDF in `_output/`
  is committed, the HTML build is not.
- Use the `quarto` skill for the deck, with KIM's `usm-academic.scss` theme.
- Before writing any slide that states a fact about Claude, search Anthropic's own sites, open the page,
  and cite it on the slide and in the pull request description.
- Work on a branch and open a pull request. Do not push to `main`.
- When a fact in `PLAN.md` turns out to be wrong or out of date, fix the slide from the source,
  note the change in `PLAN.md`, and mention it in the pull request.
