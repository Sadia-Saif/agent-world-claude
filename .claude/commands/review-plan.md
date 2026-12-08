---
description: Review a plan, schema or spec from the build agent before approving it
argument-hint: "[paste the plan, or give the file path]"
---

Review this before the operator approves it: $ARGUMENTS

Hand the document to the `spec-reviewer` subagent, then build the answer yourself from
what it returns. If the document is short enough to judge directly, do it yourself and
skip the subagent.

Answer as input type D in `.claude/skills/agent-world-build-guide/references/response-contract.md`:
verdict on approvability, then Contradictions inside the spec, Gaps a builder will hit,
Risks to weigh, Minor. Then the numbered decisions you would change, each with your pick
and the reason.

Finish with the paste-ready approval message carrying every change, in the operator's
voice, ending "Then start Phase N."

Check it against `references/context.md`: a limit that lives in an agent's prompt rather
than in code and the database is a rejection, not a note.
