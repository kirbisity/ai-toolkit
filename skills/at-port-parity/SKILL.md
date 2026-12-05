---
name: at-port-parity
description: Use when porting or rewriting a codebase to another engine, language or framework with the same behaviour — "port this to Unity", "rewrite in C#", "native version of the web app", "same behaviour, new stack" — especially a large one worth splitting across many agents. Runs a team (an Opus team-lead, Sonnet full-stack-developers, Haiku junior-engineers, a Fable visionary-strategist) against the source's own tests and a behaviour oracle as the spec.
version: 1.0.0
author: Team
status: published
---

# AT Port Parity

A port is the one large job where the spec already exists: the source and its
tests say exactly what the target must do. That makes it safe to run many
cheap agents in parallel, **if** every slice is held to evidence, not to an
agent's report. This skill sets up that team and the evidence.

Why: [Feedback loops set the ceiling](../../principles/ai-coding/feedback-loops-set-the-ceiling.md),
[Review fresh, scaled to risk](../../principles/ai-coding/review-fresh-scaled-to-risk.md),
[Slice vertically](../../principles/ai-coding/slice-vertically.md).

**Not for:** a redesign (that is at-sdlc), a port of a few files (one session
with at-build), or a source with no tests and no way to measure its behaviour
(write the oracle first, step 2, or don't port yet).

## 1. The team

| Agent | Model | Writes | Owns |
|---|---|---|---|
| `team-lead` | Opus | The ledger only | Slicing, dispatch, the merge decision |
| `full-stack-developer` | Sonnet | Target code and ported tests, in its own worktree | One slice at a time |
| `junior-engineer` | Haiku | Report files only | Running suites and parity checks, exact numbers |
| `visionary-strategist` | Fable | Nothing | The project's principles; what may differ and when |

Run the team lead as the **main agent** (`claude --agent ai-toolkit:team-lead`,
or invoke this skill in an Opus session, which then plays the lead), so the
user sees the HITL calls as they come. The other three have no `Agent` tool, so
they can't start agents of their own. Cheap models do the volume; the
expensive ones only judge.

Developers run in a worktree each (`isolation: worktree` in their definition).
A worktree branches from the target repo's **default branch**, so merge a
finished slice there before dispatching the slices that depend on it.

## 2. The parity ladder

Matching every value across stacks is often impossible: maths libraries,
float precision, operation order and library behaviour differ, so two
implementations of anything stateful or numeric drift apart.
Parity is measured in three levels, and each slice states which it must reach.

| Level | Evidence | Who judges |
|---|---|---|
| **1. Unit parity** | The source's unit tests, ported with identical cases, assertions and tolerances, pass in the target | Junior runs, lead judges |
| **2. Behaviour parity** | The target runs the same reference corpus (seeded scenarios) and its result distributions match the source's within statistical tolerance | Junior runs the checker, lead judges |
| **3. Experience parity** | Matched screenshots, recordings and hands-on sessions look and feel the same where the source intends them to | Strategist advises, **user decides** |

Level 2 needs an **oracle**: a fixed corpus run over many seeds, written as
distributions (rates, means, spreads, counts) in a format any implementation
can produce, plus a checker that scores a candidate against it (z-scores, an
allowed failure count, a per-group drift limit). If the source has none, build
it in the source language before the port starts, and check it can tell a real
change from noise: scale one constant by 0.7 and confirm the checker fails.

## 3. Setup (once, before any slice)

1. **Freeze the source.** Record its commit. The port targets that commit; later
   source changes queue as their own slices.
2. **Run the source suites and the oracle baseline** and keep their output as
   the reference. A source test that already fails is noted, not ported as a pass.
3. **Stand up the target harness:** an empty project that builds and runs its
   test framework from the command line (Unity: `-batchmode -runTests`), and a
   runner that runs the oracle corpus and writes the oracle's schema.
4. **Write the ledger** (`PARITY.md` in the target repo): one row per slice with
   source files, target files, dependencies, parity level, owner, status and
   evidence (command and result). Add a deviations section: every intended
   difference, the principle it serves and who approved it.
5. **Safety from at-unattended-run:** deny rules, worktrees per developer, CI
   running both suites on every branch, merges gated on green.
6. **Strategist pass** on the principles and the slice order before dispatch.

## 4. The loop

1. **Lead** picks every slice whose dependencies are merged and starts one
   `full-stack-developer` per slice, each in its own worktree, with a complete
   brief.
2. **Developer** ports the slice's tests, then the code, runs them, commits,
   reports.
3. **Lead** sends a `junior-engineer` to run, on that branch: the slice's tests,
   every previously passing target test, and from the first behaviour
   milestone the oracle check. Several juniors can run different seeds or parts
   of the corpus at once.
4. **Lead** merges on green evidence, updates the ledger, and releases dependent
   slices. On red: the failing evidence goes back to the developer with a
   narrower task. After two failed rounds, re-slice or escalate.
5. **At each milestone** (the core mechanisms, the main flow end to end, the
   first usable screen, each platform): the full oracle run, then a strategist
   review, then a user checkpoint for anything level 3.

Order slices core first: data and constants, then the core mechanisms and rules
(where level 2 lives), then the logic built on them, then presentation (UI,
rendering, audio) and platform. Presentation ports against an already-proven core.

## 5. Rules that keep a swarm honest

- **The source tests and the oracle are the spec.** Nobody edits an assertion,
  tolerance, fixture or the baseline to get a pass. Changing a tolerance is a
  user decision, recorded in the ledger.
- **Outcomes come from mechanisms.** A failing test or metric is evidence of a
  gap in the port's mechanism: an input, an interaction, an order of operations
  or a precision that differs from the source. Find the gap and port it
  faithfully. Never hard-code a result, tune a constant until a metric passes,
  detect a test, or report a skipped case as a pass. When a gap resists two
  rounds, the strategist runs a gap analysis before the next attempt.
- **One writer per file.** Slices don't share files; shared code is its own slice.
- **Port, don't improve.** Source bugs are ported as they are and listed; fixes
  and upgrades come after parity, as their own changes.
- **Deliberate differences** (a better renderer, a platform-native interface) are
  proposed, judged by the strategist, approved by the user, and logged.

## 6. What needs the user (HITL)

- The slice plan, before dispatch.
- Any change to a test, tolerance or baseline.
- Any deliberate deviation from the source.
- Level 3 judgments: does it look and feel right to use.
- Merging to the main branch of the target, by the gate in at-unattended-run.

## 7. Budget

Parallel width is bounded by ready slices, usually 3–6 developers and 2–4
juniors at a time. On a subscription the weekly limit is the throttle: the
juniors' test runs are cheap, the lead's reading is not, so keep the lead on
summaries and test output, never whole diffs. Watch the usage meter at each
milestone and slow the width before it runs out, not after.

## Example: a web game to Unity

The rest of this skill is domain-neutral; this is one case of it.

A JavaScript game with a seeded physics simulation, `node --test` suites and an
oracle (`tools/oracle.js` writes `oracle/baseline.json`; `tools/oraclecheck.js
candidate.json` returns PASS or FAIL). Port to Unity with C#:

- Level 1: each `test/*.test.js` becomes an EditMode test in the Unity Test
  Framework; juniors run `node --test` and `Unity -batchmode -runTests` side by
  side.
- Level 2: a Unity batchmode runner fights the oracle corpus, each fight from a
  clean state, and writes `candidate.json`; a junior runs `oraclecheck.js` on it.
- Keep `double` in the ported simulation until level 2 passes; move hot paths to
  `float` and Burst only where the oracle still passes after the change.
- Baked data files convert by script, never by hand or by model output.

---

**Version:** 1.0.0
**Status:** Stable
**Requires:** Claude Code subagents; the four agents in this plugin's `agents/`; at-unattended-run for safety
**Last Updated:** 2026-12-05
