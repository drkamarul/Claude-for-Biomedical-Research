# CLAUDE.md

@AGENTS.md

## Notes for Claude Code

- Each step is a slash command: `/step1-facts`, `/step2-references`, `/step3-draft`, `/step4-review`.
  The commands live in `.claude/skills/`; the two reviewer subagents used in step 4 live in
  `.claude/agents/`.
- Run `/step4-review` in a new session (**+ New**), so the review does not share the drafting
  session's context.
- If the human falls behind, they copy a file from `checkpoints/` into `output/`. Treat it as their own.
