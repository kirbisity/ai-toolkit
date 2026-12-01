---
description: Current best practices for building software with AI agents, ranked by importance and generalized from the ten AI-coding principles
updated: 2026-12-01
tags: [principles, ai, process]
---

# AI coding best practices

Ten rules, most important first, generalized from six 2025–26 talks
([sources](sources.md)). Each one holds across agents, models and tools.
Details that depend on one tool or model version stay in the linked
principle files.

## 1. Think before the agent types

Agents amplify your thinking, including what you skipped. Agree on what to
build before any code: let the agent ask you questions until you share the
same picture, then write it down as a short spec and plan. Review the plan
closely and the code lightly. One wrong line in a plan becomes a hundred in
the code.
→ [The human owns the thinking](human-owns-the-thinking.md)

## 2. Verification is the ceiling

An agent can only be as good as the checks it runs against. Give every task
a pass/fail check before it starts: tests (written first when possible),
types, lint, or a demo of the real output. Enforce checks with the system,
such as hooks and CI, not by asking. Spend as much effort on verifying work
as on producing it.
→ [Feedback loops set the ceiling](feedback-loops-set-the-ceiling.md)

## 3. Context is the scarce resource

Quality drops well before the context window is full. Keep each session to
one task. Send big reads to subagents that return short answers. When a
session goes wrong, don't keep correcting it: write a short handoff and
start fresh.
→ [Context is scarce](context-is-scarce.md)

## 4. Turn corrections into checks

If you correct the same mistake twice, make it impossible next time with a
lint rule, a type, a test or an architectural ban. Code is enforced on every
run, while a line in an instructions file is only a suggestion. Keep prose
instructions short and for judgement calls.
→ [Encode corrections in code](encode-corrections-in-code.md)

## 5. Guard by reversibility

Let mistakes you can undo through, because wrong code can be reverted. Use
the system to block mistakes you can't undo: deleting data, leaking secrets,
force-pushing, deploying. Deny rules, sandboxes and isolated machines are
more reliable than a person approving each command.
→ [Guard by reversibility](guard-by-reversibility.md)

## 6. The codebase is the prompt

Agents copy the patterns they see, workarounds included. Keep the codebase
clean before you automate. Build deep modules with small interfaces, design
those interfaces yourself, and test at the module boundary. Let agents fill
in the insides.
→ [The codebase is the prompt](codebase-is-the-prompt.md)

## 7. Slice vertically

Split work into thin slices that cross every layer and can be seen working,
each small enough for one session. Mark which slices can run unattended and
which need a person. Independent slices can run in parallel.
→ [Slice vertically](slice-vertically.md)

## 8. Review with fresh eyes, scaled to risk

The agent that wrote the code is the worst one to review it. Review in a
fresh context, and check "does it meet the spec" separately from "does it
meet our standards". Decide how much human review a change needs by its
risk: none for docs, one reviewer for normal changes, two for risky ones.
→ [Review fresh, scaled to risk](review-fresh-scaled-to-risk.md)

## 9. Code is the truth

Docs drift, and agents treat stale docs as fact. Keep always-loaded
instructions to what can't be read from the code. Once work ships, trust
the code and tests over the old spec, and retire or update docs that
disagree.
→ [Code is the truth](code-is-the-truth.md)

## 10. Taste is vocabulary

"Make it better" gets generic output. Name the flaw in the field's own
terms, study good examples to learn those terms, and use what you ship.
Writing code is now cheap; judgement and ownership are what you add.
→ [Taste is vocabulary](taste-is-vocabulary.md)

## Why this order

- 1 to 3 decide whether agent output is right at all. Without them, every
  rule below has less to work with.
- 4 to 6 make the setup better over time, so the same mistakes stop coming
  back.
- 7 and 8 organize the work and the review of it.
- 9 and 10 matter more as a project grows, and less on day one.

## Left out on purpose

- **Exact thresholds**, such as quality dropping at 40% of the window or
  100K tokens. They change with each model; treat them as "earlier than you
  think".
- **One tool's mechanics**, such as hook exit codes or a particular
  orchestrator model. They are in the principle files.
- **Vendor claims.** Several speakers sell the tools they describe, so
  their numbers are not repeated here. Two rules rest mainly on one
  speaker: slicing (Pocock) and reversibility guards (Hallie, first-party).
  They stay because they follow from rules 2 and 3, not because of who
  said them.
