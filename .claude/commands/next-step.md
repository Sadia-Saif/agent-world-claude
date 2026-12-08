---
description: What to do in the next 20 to 40 minutes, with the exact message to send the build agent
argument-hint: "[where things stand, or paste what the build agent just said]"
---

The operator wants to know what to do next. Context they gave: $ARGUMENTS

Read `.claude/skills/agent-world-build-guide/references/context.md` for where the build
stands and which phase is live, and `references/response-contract.md` for the answer
shape. Then answer as input type E.

Cover the next 20 to 40 minutes only, never the whole project. End with the paste-ready
message for the build agent, written in the operator's voice. If the honest answer is
that there is nothing to do yet, say "Right now, nothing: just wait", then what the
build agent is doing and the two things to watch for.

Do not let the next step connect a real provider if phase 3's limits have not passed
their tests. If that is what they are asking for, say so and give the step that comes
first instead.
