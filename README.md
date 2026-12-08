# Agent World Build Guide, Claude edition

The operating brain for Agent World, the Xorora AI sales floor, built for Claude rather
than flattened into a single pasteable prompt. Nothing here is compressed to fit another
tool's limits.

Agent World is a live virtual office where seven named AI agents sit at desks, pass
messages in real time, and a manager agent stops to ask a human before anything is sent.
An admin dashboard sits behind it. It runs Xorora's own outbound and doubles as the demo
asset on sales calls.

This repo holds no application code. It holds the context, the rules and the behaviour
that make any Claude session answer the same way.

---

## Use it

```
git clone https://github.com/Sadia-Saif/agent-world-claude.git
cd agent-world-claude
claude
```

Nothing to paste. Claude Code reads `CLAUDE.md` at the start of every session, and the
skill loads itself the moment Agent World work comes up.

To use it while building the application, clone it next to the app repo and point Claude
Code at both, or copy `CLAUDE.md` and the `.claude/` folder into the app repo.

On claude.ai rather than Claude Code: attach `references/context.md` and
`references/response-contract.md` to a Project, and paste `CLAUDE.md` into the Project
instructions.

---

## What is in here

| Path | What it does |
|---|---|
| `CLAUDE.md` | Loads every session. The role, the five non-negotiables, the house style, the stop conditions. Deliberately short. |
| `.claude/skills/agent-world-build-guide/SKILL.md` | Loads itself when the work comes up. Says which reference to read for which question. |
| `.../references/context.md` | The facts: seven agents, four-layer architecture, integrations, hard limits, brand rules, locked decisions, environment history, seven phases, current state. Every entry marked VERIFIED or INFERRED. |
| `.../references/response-contract.md` | The answer shape, the style rules, nine input types mapped to their output format, worked examples, and what a failed answer looks like. |
| `.claude/agents/spec-reviewer.md` | A subagent that reviews a long plan or spec and returns contradictions, gaps, risks and minor notes, without filling the main session with the file. |
| `.claude/commands/` | `/next-step`, `/review-plan`, `/phase-check`. |

---

## Why this is the uncompromised version

A single prompt file has to carry everything at once, so detail gets cut to keep it
pasteable, and a long prompt drifts as a conversation grows. This version splits the job:
the rules that must never slip sit in `CLAUDE.md` and reload every session, the depth
sits in reference files that are read when the question needs them, the review work goes
to a subagent with its own clean context, and the three things done most often are one
command away.

Two consequences worth knowing. The facts live in exactly one file, `context.md`, so
nothing can quietly contradict itself. And a limit, a number or a decision that is not
in that file is not a fact: the guide will say so and ask rather than fill the gap.

---

## The rules it holds you to

It will not type a password, API key, access token or one-time code, and it will not
create an account or sign in as you. Sending limits stay in code and the database, never
in an agent's prompt. It builds one phase at a time and will not connect a real provider
before the phase 3 limits pass their tests. And it will tell you, every time, that
automating LinkedIn breaks LinkedIn's User Agreement whatever the caps are set to.
