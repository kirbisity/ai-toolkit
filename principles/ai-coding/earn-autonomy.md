---
description: Earn autonomy with evidence — start agents narrow and supervised, widen their scope as their record shows it is safe, and narrow it again when it doesn't
updated: 2026-12-06
tags: [principles, ai, process, security]
---

# Earn autonomy with evidence

**Start an agent with narrow scope and human sign-off. Widen what it may do
on its own as its record shows that is safe. Take scope back when it isn't
used or goes wrong.**

## Why

- Under-trust wastes the agent; over-trust lets it do what nobody expected.
  The aim is appropriate trust, not more trust.
- A human approving every step doesn't scale, and people rubber-stamp
  prompts they see all day.
- Ability is uneven: an agent trusted with one kind of task may not be
  trustworthy with another. Trust is earned per kind of work.
- Evidence (passing checks, low-risk history, approvals that are always
  granted) is a better basis for widening scope than a feeling.

## Evidence

- **Pocock:** run the loop by hand first to tune the prompt, then let it run
  unattended in a sandbox.
- **Hallie:** gate merges on risk: docs on green checks alone, normal
  changes with one reviewer, risky ones with two.
- **Runkle:** "progressive disclosure of autonomy". Her email agent drafts
  for approval first; as its memory of her edits and rejections improves,
  it earns the right to send routine mail alone.
- **Avilla:** trust layers of model, boundaries, watching and responding.
  Policies have three tiers: a base every agent gets, a human-signed ceiling
  no agent may pass, and a session policy that can grow up to the ceiling.
  Access unused for two weeks shrinks back; access that is always approved
  can be promoted into the standing policy. Both can be automated.
- **Friedman:** the auto-approval lane (about 30% of PRs by his estimate)
  should grow over time as mitigations lower risk.
- **Cefalu (Factory):** security fixes from recurring scans auto-merge when
  the checks pass; the orchestrator asks for approval more or less often
  depending on how hands-on the user chose to be.

## How we apply it

- at-unattended-run 1.0.0: merges gated on risk, with deny rules and a
  sandbox as the fixed floor.
- at-unattended-run 1.1.0, Widen autonomy on evidence: a new kind of task
  starts in the strictest merge row and moves only on a record; unused
  access is dropped; a stop-everything plan exists before long runs.

## Related

- [Guard by reversibility](guard-by-reversibility.md): the floor that never
  widens.
- [Review fresh, scaled to risk](review-fresh-scaled-to-risk.md): the lanes
  that decide what a human sees.
