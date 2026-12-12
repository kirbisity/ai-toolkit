# Skills

Reusable Claude Code skills and workflows.

## Available Skills

- **[at-principle-modularize](at-principle-modularize/SKILL.md)** (v1.0.0) — **generic, any system**
  - Generic core, specific data: content behind one seam, so a new level or route is a file
  - Layers point one way; UI, harness, tests and services are swappable adapters over a small, deep API
  - Boundaries enforced in code (module rules, architecture tests), not docs

- **[at-code](at-code/SKILL.md)** (v1.3.0)
  - Universal coding principles for all languages
  - A mistake corrected twice becomes a lint rule, type or test; deep modules tested at their boundary
  - Naming, comments, documentation, error handling, reusability
  - Language detail in [coding-standards/](at-code/coding-standards/README.md)

- **[at-build](at-build/SKILL.md)** (v3.1.0)
  - One-off loop: Isolate → Test first → Change → Verify → Ship
  - No spec, no KB writes; escalates to at-sdlc when a decision appears

- **[at-sdlc](at-sdlc/SKILL.md)** (v1.2.0) — the SDLC entry point
  - Input: the project's `intent.md` plus your prompts
  - Align → Spec → Isolate → Plan → Implement → Review → Verify → Ship → Close out
  - Phases routed to `superpowers` by default (see [docs/superpowers.md](../docs/superpowers.md)),
    with alternates from other plugins; manual fallback when absent
  - Research snapshot before the spec in existing code; plans as vertical slices tagged AFK or HITL
  - Review by fresh agents (a spec pass and a standards pass), human review scaled to risk; specs and plans kept current in the KB

- **[at-context-budget](at-context-budget/SKILL.md)** (v1.0.0)
  - For long sessions, repeated corrections, big reads and handoffs
  - Subagents for big reads; past ~40% or after repeated corrections, a handoff file and a fresh session

- **[at-unattended-run](at-unattended-run/SKILL.md)** (v1.0.0)
  - For overnight, background, cloud or many-session work
  - Sort risks by whether they can be undone; deny rules, sandbox or cloud; hooks that exit 2; CI; merges gated on risk

- **[at-search](at-search/SKILL.md)** (v1.0.0)
  - Read-only lookup in the knowledge base: L1 INDEX → L2 files → L3 full text
  - Escalates only as far as the question needs; "deep" starts at L3

- **[at-sleep](at-sleep/SKILL.md)** (v0.1.1, draft)
  - Distills shipped working memory into knowledge after fact-checking each claim
  - Condenses existing knowledge: merge duplicates, drop superseded facts, tighten

- **[at-paperwork](at-paperwork/SKILL.md)** (v1.0.0) — **non-coding**
  - Carries real-world tasks (applications, filings, signatures, mailings) to verified completion
  - Done stages kept separate, backward scheduling, evidence grades, gap triage, stop rules

- **[at-music-suno](at-music-suno/SKILL.md)** (v1.0.0)
  - Re-lyrics a reference song with Suno; the user judges every take by ear
  - Refused upload → measured style profile; lyrics at 60–80% of the reference syllables
  - Rate → trash → iterate, then Cover the winner (Audio Influence 65–75%)
  - Unclear edited lines: respell, enunciation style, ~55% influence

- **[at-philosophical-thought](at-philosophical-thought/SKILL.md)** (v1.0.0) — **generic, any subject**
  - Mechanism, ledger, scales, time, odds, the other edge, mirror, distil: one move at a time
  - Grounded claims, no moralising, the mirror only when invited; stop when a move adds nothing

- **[at-anti-defensive-bias](at-anti-defensive-bias/SKILL.md)** (v1.0.0) — **generic, any conversation**
  - On correction or contradicting evidence: proof overrides prior context, pivot in one line, rebuild
  - The user can be wrong too: assertions get checked, pressure alone doesn't move the answer

- **[at-honest-talk](at-honest-talk/SKILL.md)** (v1.0.0) — **generic, any conversation**
  - Understands the user but judges independently: what they want to hear vs what evidence supports
  - Sorts fact, inference, preference and wish; calibrated certainty; official sources up front

- **[at-prioritize](at-prioritize/SKILL.md)** (v1.9.0) — **generic, any list of options**
  - Picks the most valuable space over 1–2 years from stakeholder preferences, business data and a scored matrix
  - Dated asks to named deciders, send-by and check dates; hints never move scores
- **[at-yt-transcript](at-yt-transcript/SKILL.md)** (v1.0.0)
  - YouTube links → clean transcript, Haiku summary and metadata, one folder per topic
  - Speaker authority tier (A builder → D unclear) plus bias; index ranked by tier, then views
  - Bundled `scripts/yt-summary.py`: 429 fallback, duplicate skip, `--reindex`

- **[at-blender-head](at-blender-head/SKILL.md)** (v1.0.0)
  - Sculpt: eight stages from UV sphere to character, at 0.05 then 0.0085 voxel, with brush settings and fixes
  - FaceBuilder: photo set, rough then fine pin rounds, residuals, texture
  - Built from two transcripts (CG Boost, KeenTools); game-ready steps out of scope

- **[at-unity-graphics](at-unity-graphics/SKILL.md)** (v1.0.0)
  - Seven principles (realism is mostly light; precompute what doesn't move; imitate a camera) and a table of realism mechanisms with their cost
  - Setup, modeling for real-time (LODs, high-to-low bake, lightmap UVs), PBR materials, trim sheets, channel packing, lighting modes, probes, SSR, volumetrics, decals, terrain and vegetation, post
  - Built from five transcripts across URP, HDRP and built-in; fixes table for flat, leaky, dark or slow scenes

- **[at-port-parity](at-port-parity/SKILL.md)** (v1.0.0)
  - Ports a codebase to another engine or language with the same behaviour, split across a team of agents
  - Opus `team-lead` slices and merges; Sonnet `full-stack-developer`s port in parallel worktrees;
    Haiku `junior-engineer`s run the checks; Fable `visionary-strategist` guards the project's principles
  - Parity ladder: unit tests ported unchanged → behaviour oracle within statistical tolerance → look and feel, judged by the user
  - The source's tests and oracle are the spec: no edited assertions, tuned constants or skipped cases
  - Outcomes come from mechanisms: a failing result is read as a gap in the port's mechanism, never patched directly

- **[at-game-design](at-game-design/SKILL.md)** (v1.4.0)
  - Iterative loop for games and other feel-driven work, where "does it feel
    right?" is the real test
  - Loop: Clarify → Concept to Spec → Spec to Build → Play → Learn
  - Measurement is the gate: measure before and after, in the running thing
  - Keeps a cycle journal (`working-memory/general/logs/game-design-log.md` in the AT memory root) and
    runs an unprompted self-review that proposes its own revisions
  - Needs no plugin; composes with at-sdlc when the change is large

## AT Memory Root

Skills write logs, specs and plans to a private repo kept outside this plugin
(`ai-toolkit-kb`). They find it from one line in `~/.claude/CLAUDE.md`:

```
AT memory root: ~/Documents/unix_workspace/ai-toolkit-kb
```

Without that line they use a sibling folder named `ai-toolkit-kb`, and otherwise ask.

Every skill that writes there reads `<root>/SCHEMA.md` first and writes only
with Write or Edit. The plugin's hooks (`hooks/hooks.json`) then deny paths
SCHEMA does not allow and, after each write, stamp `updated`, lint the file and
refresh `INDEX.md`. Superpowers specs and plans for tracked projects are
redirected from `docs/superpowers/` into the KB, and a session-start note flags
unpushed KB work. Shell redirects bypass the hooks; the KB's pre-commit hook
and CI catch those.

## Using Skills

Reference in Claude Code:

```
Use skill at-code for coding conventions
Use skill at-sdlc for a feature or change worth remembering
Use skill at-build for a one-off task
Use skill at-game-design for game mechanics, balance, and feel
```

Or read directly:

```
See skills/at-code/SKILL.md
See skills/at-sdlc/SKILL.md
See skills/at-build/SKILL.md
See skills/at-game-design/SKILL.md
```

## Adding Skills

Create `skills/<skill-name>/SKILL.md`:

```markdown
---
name: skill-name
description: What this skill does
version: 1.0.0
author: Your name
status: published
---

# Skill Title

[Content...]
```

Update this README with the new skill.

---

Last Updated: 2026-10-10
