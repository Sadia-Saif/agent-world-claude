---
description: Confirm a phase is actually finished against its gate before moving on
argument-hint: "[phase number, and the app URL if it is running]"
---

Check whether this phase is genuinely done: $ARGUMENTS

Read the phase table in `.claude/skills/agent-world-build-guide/references/context.md`
and take that phase's gate as the standard. Nothing passes on the build agent's say-so.

Look yourself where you can: open the running app and check each page, read the repo,
read the test output. Then answer as input type H: what is done, what is running, what
broke, each stated as what you checked rather than what you were told.

Then split "to fix" into what you have already sent the build agent and what is theirs,
such as logo files, a browser login you cannot do, or keys.

Close with either the paste-ready message that starts the next phase, or the single
thing blocking it. Phase 3 is the hard gate: do not confirm it until every limit has a
test that proves it stops a send, including a deliberate attempt to go past the cap.
