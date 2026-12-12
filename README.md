# AI Toolkit

Claude Code plugin: superpowers-backed SDLC workflow plus universal coding principles.

**v3.5.0** | **MIT License**

---

## Quickstart

Two installs. Superpowers is the default executor for at-sdlc and at-build —
without it their phases run by hand. at-code and at-game-design need no plugin.

```
/plugin install superpowers@claude-plugins-official
/plugin marketplace add kirbisity/ai-toolkit
/plugin install ai-toolkit@ai-toolkit
```

Confirm with `/plugin list`; both `superpowers` and `ai-toolkit` must appear.

## Invoke

```
/at-sdlc         # the SDLC: intent + prompts -> spec -> build -> review -> ship -> docs
/at-build        # one-off loop: isolate -> test first -> verify -> ship
/at-code         # coding principles only
/at-game-design  # the feel loop: clarify -> spec -> build -> play -> learn
/at-search       # find it in the KB: index -> files -> full text
/at-sleep        # distill working memory into knowledge, condense knowledge
/at-paperwork    # non-coding: deadlines, documents, third parties, handoffs
/at-music-suno   # re-lyric a reference song with Suno: profile, generate, rate, cover
/at-yt-transcript # YouTube links -> transcript, summary, speaker authority, filed by topic
/at-blender-head  # realistic head in Blender: sculpt from a sphere or FaceBuilder from photos
/at-unity-graphics # realistic Unity scenes: modeling, PBR, baked/mixed light, probes, terrain, post
/at-principle-modularize # generic: generic core and data, one-way layers, adapters at the edges, small APIs
/at-port-parity   # port a codebase with a team of agents, held to the source's tests and a behaviour oracle
/at-honest-talk  # generic: independent, calibrated judgment on your ideas and decisions
/at-anti-defensive-bias  # generic: on correction, evidence over continuity; no rationalizing
/at-philosophical-thought  # generic: take any subject (story, film, project, decision) past its surface
/at-prioritize             # generic: prioritize the most valuable space, and make sure the next step runs
```

Or plain language — `use at-sdlc to add feature X`. Skills also self-trigger
when a request matches their description.

Superpowers skills are callable directly, namespaced `superpowers:<skill>`:

```
/superpowers:brainstorming
/superpowers:test-driven-development
/superpowers:systematic-debugging
```

at-sdlc routes these for you, so reach for them individually only when you
want one phase in isolation.

---

## What's Included

### Skills (19)
- **at-port-parity** (v1.0.0) — Ports a codebase to another engine or language with a team: an Opus team lead slices and merges, Sonnet developers port in parallel worktrees, Haiku juniors run the checks, a Fable strategist guards the project's principles; parity measured at unit, behaviour (oracle) and experience level
- **at-principle-modularize** (v1.0.0) — Generic, any system (game engine, web service, app): a generic core with content as data behind one seam, layers that point one way, UI, harness and services as swappable adapters, small deep APIs, boundaries enforced in code
- **at-code** (v1.3.0) — Universal coding principles for all languages; repeated corrections become checks, deep modules
- **at-build** (v3.1.0) — One-off loop for tasks that leave no decision to remember
- **at-sdlc** (v1.2.0) — The SDLC entry point: intent-driven spec, research first in existing code, vertical AFK/HITL slices, routed phases (superpowers by default), fresh-agent review scaled to risk, docs close-out
- **at-context-budget** (v1.0.0) — Keeps sessions in the range where the model works best: subagents for big reads, a handoff file and a fresh session instead of another correction
- **at-unattended-run** (v1.0.0) — Sets up overnight, background or many-session work so the system enforces safety: deny rules, sandbox or cloud, hooks that exit 2, CI, merges gated on risk
- **at-search** (v1.0.0) — Read-only KB lookup that escalates from the index to full text
- **at-sleep** (v0.1.1, draft) — Fact-checks and distills working memory into knowledge, then condenses knowledge
- **at-paperwork** (v1.0.0) — Non-coding: carries deadline-bound real-world tasks (applications, filings, signatures, mailings) through people, institutions and documents to verified completion
- **at-music-suno** (v1.0.0) — Re-lyrics a reference song with Suno: a measured style profile when the upload is refused, lyrics sized to the melody, a rate-and-trash loop, Cover to lock a winner, and fixes for crammed or unclear lines
- **at-anti-defensive-bias** (v1.0.0) — Generic: when corrected or shown contradicting evidence, lets proof override prior context, admits the error in one line and rebuilds the answer, while still checking bare assertions
- **at-philosophical-thought** (v1.0.0) — Generic: eight moves (mechanism, ledger, scales, time, odds, the other edge, mirror, distil) that take a story, film, project or decision past its surface to what it is about and what transfers
- **at-prioritize** (v1.9.0) — Generic: scores options on impact, alignment, affinity, cost and odds, weighs stakeholders, picks the most valuable space, and dates the ask, send and check; reads an optional private profile
- **at-honest-talk** (v1.0.0) — Generic, not coding-specific: understands the user but keeps independent, calibrated judgment, separating what they want to hear from what the evidence supports
- **at-yt-transcript** (v1.0.0) — Turns YouTube links into a transcript, summary and metadata filed by topic, rates each speaker's authority (builder, practitioner, educator, unclear) and bias, and skips videos already saved
- **at-blender-head** (v1.0.0) — A realistic human head in Blender: sculpt from a sphere (big shapes first at low resolution, landmarks, Mask + Move fixes, proportion checks, ears, neck) or build a likeness from photos with KeenTools FaceBuilder (two-round pin alignment, texture)
- **at-unity-graphics** (v1.0.0) — Realistic graphics in Unity: principles (light first, precompute what doesn't move, fake detail in textures), realism mechanisms with their cost, and a workflow from project setup and modeling for real-time through materials, lighting, probes, terrain and post-processing, with fixes
- **at-game-design** (v1.4.0) — The loop for games and other feel-driven work, where the test is whether it plays right: Clarify → Spec → Build → Play → Learn, gated on measuring the running thing, with a self-review that proposes its own revisions

### Dependency
- **superpowers** (>=6.0.0) — External MIT skills library ([obra/superpowers](https://github.com/obra/superpowers)) the default executor for at-sdlc's phases

### Hooks
- `hooks/hooks.json`:
  - **Before each write:** guards writes to the AT memory root against its `SCHEMA.md`, and redirects superpowers specs and plans for KB-tracked projects from `docs/superpowers/` into the KB.
  - **After each write:** stamps `updated`, lints the file and re-indexes.
  - **At session start:** flags uncommitted or unpushed KB work.
  - Inert for every other path. Tests: `python3 -m unittest discover -s hooks/tests`.

### Agents (4)
The port team used by at-port-parity. Each pins its model, so a swarm spends
cheap tokens on volume and expensive ones on judgment.

| Agent | Model | Role |
|---|---|---|
| `team-lead` | Opus | Slices the work, dispatches, judges evidence, merges; writes no production code. Run as the main agent: `claude --agent ai-toolkit:team-lead` |
| `full-stack-developer` | Sonnet | Ports one slice, tests first, in its own worktree; may not touch tests or tolerances |
| `junior-engineer` | Haiku | Runs suites and parity checks, reports exact numbers; edits nothing but its reports |
| `visionary-strategist` | Fable | Read-only, any domain: outcomes must come from mechanisms, so a wrong result is read as a gap in the mechanism, never patched; judges plans, results and shortcuts against that and the project's own principles |

### Private Knowledge (separate repo)
Knowledge and working memory live in the private **ai-toolkit-kb** repo, not here.
Point the skills at it with one line in `~/.claude/CLAUDE.md`:

```
AT memory root: ~/Documents/unix_workspace/ai-toolkit-kb
```

Without it, skills look for a sibling folder named `ai-toolkit-kb`, then ask.

---

## Quick Principles

**Naming:** Clear and descriptive. `fetch_data()` not `fd()`.

**Comments:** Explain WHY only. Good code is self-explanatory.

**Functions:** Do one thing well. General-purpose beats task-specific.

**Error handling:** Return sensible defaults. Never swallow errors silently.

**Syntax:** Simple over clever. Loops over complex comprehensions.

For AI-coding practice (context, slices, checks, review, safety, taste), see
[principles/](principles/README.md).

---

## Directory Structure

```
ai-toolkit/  (this repo, public)
├── .claude-plugin/        plugin.json, marketplace.json
├── skills/                at-build, at-code (+ coding-standards/), at-game-design,
│                          at-sdlc, at-search, at-sleep, at-context-budget, at-unattended-run,
│                          at-paperwork (non-coding), at-music-suno,
│                          at-honest-talk, at-anti-defensive-bias, at-philosophical-thought, at-prioritize (generic)
├── principles/            why the skills work as they do: one article per principle
├── hooks/                 KB guard + post-write (inert outside the KB)
├── agents/                the port team: team-lead, full-stack-developer, junior-engineer, visionary-strategist
├── docs/                  decision-log, superpowers reference
├── README.md
└── LICENSE

ai-toolkit-kb/  (private, the AT memory root)
├── SCHEMA.md  INDEX.md    rules; generated index
├── knowledge/             general/, projects/<p>/{intent.md, business-logic/, architecture/}
├── working-memory/        general/{specs,plans,logs}/, projects/<p>/{specs,plans}/
└── system/                kb.py (lint, index, guard) + tests
```

Skills are auto-discovered from `skills/<name>/SKILL.md` — adding one needs no
manifest edit.

---

## How It Works

Three layers, each owning one thing:

| Layer | Owns | Source |
|-------|------|--------|
| **at-sdlc** | Which phase runs, when, and which skill runs it | this repo |
| **superpowers** | How each phase is executed | external plugin |
| **at-code** | Naming, comments, error handling, syntax | this repo |

Superpowers governs **process**, at-code governs **style**. Both apply inside
every phase, so they never compete.

### Phase → Skill Routing

See the Routing table in [skills/at-sdlc/SKILL.md](skills/at-sdlc/SKILL.md): superpowers by
default, alternates (e.g. mattpocock-skills) by condition, personal overrides in
the KB's `knowledge/general/skill-routing.md`. Forked skills are listed in
[docs/forks.md](docs/forks.md).

Result: consistent process from an upstream library, consistent style from ours.

---

## Local Development

To run uncommitted changes, add your clone as a marketplace instead of the GitHub repo:

```
/plugin marketplace add /path/to/ai-toolkit
/plugin install ai-toolkit@ai-toolkit
```

Editing a `SKILL.md` then takes effect on the next session start.

---

## Documentation

| Need | See |
|------|-----|
| Installation | Quickstart above |
| Skills guide | `skills/README.md` |
| Why the skills work as they do | [`principles/`](principles/README.md) |
| Coding standards | `skills/at-code/coding-standards/` |
| Superpowers dependency | `docs/superpowers.md` |
| Design decisions | `docs/decision-log.md` |
| Forked skills | `docs/forks.md` |

---

## Code Review Checklist

- [ ] Names are descriptive and clear
- [ ] Comments explain WHY, not WHAT
- [ ] Functions do one thing
- [ ] Error handling is present
- [ ] No hardcoded paths or IDs
- [ ] Matches project style

---

## What to Avoid

- Abbreviations in names
- Comments restating code
- Advanced syntax for complexity
- Functions with 5+ parameters
- Hardcoded configuration
- Silent error handling

---

## Troubleshooting

**Skills not loading?**
Check: `~/.claude/plugins/ai-toolkit/skills/` exists

**at-sdlc phase skills not resolving?**
Check: `/plugin list` shows `superpowers` (and any alternate you named). Missing skills fall back to running the phase by hand.

**Skills can't find logs, specs or plans?**
Check: `~/.claude/CLAUDE.md` has the `AT memory root:` line, or `ai-toolkit-kb`
is cloned next to your project.

---

## Contributing

**Add skills:** Create `skills/<name>/SKILL.md`

**Add agents:** Create `agents/<name>.md`

**Record knowledge:** In ai-toolkit-kb, never in this repo

---

## License

MIT — See LICENSE file

---

**Ready?** Start with `Use skill at-code`


---

[GitHub](https://github.com/kirbisity/ai-toolkit) | [License](LICENSE) | v3.5.0
