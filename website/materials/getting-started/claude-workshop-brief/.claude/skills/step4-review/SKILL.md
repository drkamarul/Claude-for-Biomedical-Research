---
name: step4-review
description: Step 4 of the brief communication workflow. Verify every number and reference in the draft, run two independent reviewer subagents, and log every correction.
disable-model-invocation: true
---

# Step 4: Verify and review

Based on Phases 6 to 12 of the model paper's protocol (verification gate, independent review agents,
integrity check and correction tracking). Run this step in a **new session** (+ New), as the model
paper did with its second session, so the reviewer does not share the drafting session's context.

## Do this

1. **Number check.** List every number in `output/03_draft.md` and `output/03_figure.svg`. Mark each
   one MATCH or MISMATCH against `output/01_facts.md` and `data/`.
2. **Reference check.** For each citation in the draft, confirm it is VERIFIED in
   `output/02_references.md` and that the cited paper supports the sentence it is attached to. Mark
   each SUPPORTED, NOT SUPPORTED or CANNOT TELL.
3. **Independent review.** Run the `clinical-reviewer` and `methods-reviewer` subagents on
   `output/03_draft.md`. Each returns no more than 5 numbered comments.
4. **Write `output/04_review.md`** with four sections: the number check table, the reference check
   table, the reviewer comments, and a **correction log**. Each row of the log gives the issue,
   where it is, the proposed fix, and status (PROPOSED).
5. Do **not** edit the draft. Stop and ask me which corrections to apply. The human makes the
   final check, as the model paper's authors did.
