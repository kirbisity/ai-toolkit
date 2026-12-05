---
name: decision-log
description: Architecture Decision Records (ADRs) for the AI-Toolkit
metadata:
  type: kb
  version: 1.0.0
---

# Architecture Decision Log

Record of significant architectural and organizational decisions.

## ADR-001: Monolithic Repository Structure

**Date:** 2025-09-13  
**Status:** ACCEPTED  
**Author:** Team

### Context
Need a comprehensive AI SDLC repository that captures:
- Persistent knowledge (KB) that rarely changes
- Delta knowledge (Memory) that evolves
- Reusable skills and prompts
- Current work context

Three architectural options were evaluated: Monolithic, Federated, Hub-and-Spoke.

### Decision
Implement **Monolithic Architecture (Option 1)** as the primary structure.

- Single repository (`ai-toolkit/`)
- Clear separation: `kb/`, `memory/`, `skills/`, `workspace/`
- All components in one place
- Easy navigation and discovery

### Rationale

**Advantages:**
- ✅ Simple to set up and understand
- ✅ Single source of truth
- ✅ No cross-repo synchronization
- ✅ Suitable for 1-5 developers
- ✅ Easy to migrate later if needed
- ✅ Fast onboarding for new team members

**Tradeoffs:**
- ⚠️ Scaling limits (1000+ files would be challenging)
- ⚠️ Shared commit history
- ⚠️ No separate ownership boundaries

### Consequences

1. **Discovery:** All resources in one place = easy finding
2. **Maintenance:** One team maintains everything
3. **Versioning:** KB versions separately, memory append-only
4. **Scaling:** Plan migration to Option 3 (Hub-and-Spoke) at 5+ developers
5. **Flexibility:** Can convert to Option 2 (Federated) if team structure changes

### Migration Path

**When to migrate to Option 3 (Hub-and-Spoke):**
- Team grows to 5+ developers
- Multiple independent projects
- Clear ownership boundaries needed
- Selective deployment patterns emerge

**When to migrate to Option 2 (Federated):**
- Team exceeds 10 developers
- Long-lived, independent projects
- Strong organizational boundaries
- Need for independent versioning/release cycles

### Alternatives Considered

**Option 2: Federated Structure**
- Separate repos: KB, Memory, Skills, Workspace
- Pros: Clear ownership, independent versioning, scales to 100+
- Cons: Complex setup, cross-repo sync overhead, operational burden
- **Rejected:** Too heavy for current team size

**Option 3: Hub-and-Spoke**
- Central hub + project/team spokes
- Pros: Scales gracefully, balances centralization/distribution
- Cons: Moderate complexity, potential duplication
- **Rejected:** Premature until team grows

### Related Decisions
- [ADR-002: Persistent vs Delta Knowledge](#adrazr-002-persistent-vs-delta-knowledge)
- [ADR-003: Memory as Append-Only](#adrazr-003-memory-as-append-only)

---

## ADR-002: Persistent vs Delta Knowledge

**Date:** 2025-09-13  
**Status:** ACCEPTED  
**Author:** Team

### Context
Repository contains two types of knowledge with different properties:
1. **Persistent:** Standards, patterns, tool docs (stable, long-term)
2. **Delta:** Learnings, feedback, project context (evolving, discovered)

These require different storage, versioning, and update strategies.

### Decision

**Persistent Knowledge (KB):**
- Location: `kb/`
- Versioning: Semantic (1.0.0, 1.1.0, 2.0.0)
- Update: Quarterly or less
- Stability: High
- Scope: Universal/team-wide

**Delta Knowledge (Memory):**
- Location: `memory/`
- Versioning: None (append-only, immutable)
- Update: Weekly or as discovered
- Stability: Medium
- Scope: Project/team-specific

### Rationale

**Why Separate?**
- Different lifecycle: KB changes slowly, Memory grows continuously
- Different discovery: KB is reference, Memory is learning
- Different confidence: KB is proven, Memory is emerging
- Different lifespan: KB is long-term, Memory accumulates forever

**Why Append-Only Memory?**
- Preserves history of learning
- No destructive changes
- Easier to track when patterns changed
- Supports pattern evolution (old → new)

**Why Semantic Versioning for KB?**
- Standards need versioning for compliance
- Breaking changes need clear markers
- Teams need to know what changed

### Consequences

1. **Discovery:** Users know where to look (KB for standards, Memory for insights)
2. **Maintenance:** Different strategies per type (review KB, append Memory)
3. **Migration:** Patterns can promote from Memory to KB when stable
4. **Archiving:** KB archives old versions, Memory keeps all
5. **Confidence:** Users understand stability of each

### Migration: Memory → KB

When a pattern is proven stable:

```
memory/learned-patterns/my-pattern.md
    → kb/architectural-patterns/my-pattern.md (v1.0.0)
    → Note in memory with link to KB
```

### Related Decisions
- [ADR-001: Monolithic Repository](#adrazr-001-monolithic-repository-structure)
- [ADR-003: Memory as Append-Only](#adrazr-003-memory-as-append-only)

---

## ADR-003: Memory as Append-Only

**Date:** 2025-09-13  
**Status:** ACCEPTED  
**Author:** Team

### Context

Memory files (feedback, patterns, learnings) need to evolve as understanding improves. However, destructive changes lose valuable history.

Options:
1. Mutable (change existing entries)
2. Append-only (add new entries, never delete)
3. Versioned snapshots (new file per update)

### Decision

**Memory is append-only with linking:**

- Never modify existing entries
- Always add new entries below
- Link old → new entries when superseding
- Note deprecation but keep for history

### Rationale

**Preserve History:**
- See how understanding evolved
- Reference past decisions and why they changed
- Identify patterns in pattern evolution

**Reduce Errors:**
- No accidental deletions
- No conflicts if multiple people update
- Git history is immutable proof

**Track Evolution:**
- New pattern discovered → add entry
- Pattern refined → link related entries
- Pattern deprecated → mark and link replacement

### Format

```markdown
## Pattern Name (v1)
- **Discovered:** 2025-09-10
- **Evidence:** Observed 5 times
- **Status:** Active

... description ...

## Pattern Name (v2) [REFINED]
- **Discovered:** 2025-09-13
- **Related:** [[Pattern Name v1]]
- **Status:** Active

... refined description ...

## [ARCHIVED] Old Pattern
- **Superseded by:** [[New Pattern]]
- **Reason:** No longer observed
```

### Consequences

1. **Growth:** Memory files grow over time (by design)
2. **History:** Full learning history preserved
3. **Navigation:** Need to link related versions
4. **Clarity:** Mark status (Active/Archived/Superseded)
5. **Indexing:** May need search as files grow large

### Maintenance

**Monthly Review:**
- Check for related patterns to consolidate
- Link old → new entries
- Mark stale patterns as archived

**Quarterly Cleanup:**
- Consolidate similar patterns
- Update links
- Identify patterns ready for KB promotion

### Related Decisions
- [ADR-002: Persistent vs Delta Knowledge](#adrazr-002-persistent-vs-delta-knowledge)
- [ADR-001: Monolithic Repository](#adrazr-001-monolithic-repository-structure)

---

## ADR-004: Skills Marketplace Structure

**Date:** 2025-09-13  
**Status:** ACCEPTED  
**Author:** Team

### Context

Skills (Claude Code automations, prompts, workflows) need to be discoverable, versioned, and curated. Need to distinguish between draft and production.

### Decision

**Skills organized in four categories:**

1. **Published** (`skills/published/`) — Production-ready, versioned
2. **Draft** (`skills/draft/`) — In development, gathering feedback
3. **Prompts** (`skills/prompts/`) — Reusable prompt templates
4. **Workflows** (`skills/workflows/`) — Multi-step automation flows

**Published skills:**
- Semantic versioning (1.0.0+)
- Reviewed and tested
- Documented with examples
- Included in registry

**Draft skills:**
- No version number yet
- Gathering feedback
- Not production-ready
- Path to publish via review

### Rationale

**Clear Curation:**
- Users know published skills are stable
- Draft is experimental (opt-in)
- Quality bar for production

**Easy Discovery:**
- Published registry (`skills/README.md`)
- Clear separation
- Dependency tracking

**Versioning:**
- Users can reference specific versions
- Breaking changes marked clearly
- Backward compatibility tracked

### Related Decisions
- [ADR-005: Workspace as Daily Update](#adrazr-005-workspace-as-daily-update)

---

## ADR-005: Workspace as Daily Update

**Date:** 2025-09-13  
**Status:** ACCEPTED  
**Author:** Team

### Context

Project status, blockers, and priorities need to be current and accessible. Workspace is for active work, not permanent record.

### Decision

**Workspace files updated daily:**
- `workspace/current-projects.md` — What we're doing (updated daily)
- `workspace/blockers.md` — Known issues (updated as needed)
- `workspace/priorities.md` — Focus areas (updated weekly)

**No versioning or semantic meaning.** Append-only, resolved items archived.

### Rationale

**Fresh Context:**
- Team always knows current status
- Discovery of what's being worked on
- Visibility into blockers

**Not Historical Record:**
- Old entries archived, not kept
- Current projects are what matter
- Prevents clutter

**High Turnover:**
- Changes daily/weekly
- Low ceremony updates
- No review process needed

### Related Decisions
- [ADR-004: Skills Marketplace](#adrazr-004-skills-marketplace-structure)

---

## ADR-006: Depend on Superpowers Rather Than Reimplement Workflow Mechanics

**Date:** 2026-09-20  
**Status:** ACCEPTED  
**Author:** Team

### Context

at-build v1 described its four phases (Code, Review, Test, Deploy) as prose
guidance. Each phase told an agent what to care about but gave it no executable
process, so output quality varied between runs — particularly around testing
discipline and what counted as "done."

The [superpowers](superpowers.md) library (MIT, obra/superpowers)
provides 15 tested, self-triggering skills covering exactly these phases, plus
three at-build lacked entirely: brainstorming, worktree isolation, and
planning.

Three options were evaluated:

1. **Keep reimplementing** — continue expanding at-build's own prose
2. **Vendor** — copy superpowers skills into `skills/`
3. **Depend** — require the superpowers plugin, orchestrate its skills

### Decision

Implement **Option 3 (Depend)**. at-build v2.0.0 becomes an orchestration
layer that sequences superpowers skills.

- superpowers declared as a plugin dependency in `plugin.json` (>=6.0.0)
- at-build phases reference skills as `superpowers:<skill-name>`
- Nothing from superpowers is copied into this repository
- at-code remains ours and applies inside every phase

### Rationale

**Why not Option 1 (reimplement):**
- ❌ Duplicates work already done better elsewhere
- ❌ Our prose cannot self-trigger the way skills do
- ❌ Ongoing maintenance cost for non-differentiating content

**Why not Option 2 (vendor):**
- ❌ Vendored copies drift from upstream and silently go stale
- ❌ We would inherit maintenance of code we did not write
- ❌ Duplicate skill names collide if the user also installs the plugin

**Why Option 3:**
- ✅ Upstream fixes and new skills arrive without our involvement
- ✅ Clear ownership boundary: their process, our sequencing, our style
- ✅ at-build shrinks to what is actually ours
- ✅ MIT license permits either path, so the choice is purely maintenance

### Consequences

1. **Hard prerequisite:** at-build does not function without the superpowers
   plugin installed. Documented in README and the skill's `requires` field.
2. **Upgrade coupling:** a renamed or removed upstream skill breaks a phase
   reference silently. Mitigated by the upgrade policy in
   [superpowers](superpowers.md) — diff the skill list on every
   major bump.
3. **Breaking change:** at-build 1.0.0 → 2.0.0. Existing users must install a
   plugin they did not previously need. A migration table ships in the skill.
4. **Layer discipline:** contributors must know which layer a change belongs to.
   Process changes go upstream; sequencing changes go in at-build; style
   changes go in at-code.
5. **Testing shifts left:** TDD becomes the inner loop of implementation instead
   of a phase that follows it.

### Alternatives Considered

See Options 1 and 2 above — both rejected on maintenance grounds, not capability.

### Related Decisions
- [ADR-004: Skills Marketplace Structure](#adr-004-skills-marketplace-structure)
- [ADR-002: Persistent vs Delta Knowledge](#adr-002-persistent-vs-delta-knowledge)

---

## ADR-007: Split Knowledge and Working Memory into a Private Repo

**Date:** 2026-10-10
**Status:** ACCEPTED (supersedes ADR-001 and ADR-005)
**Author:** Team

### Context
The toolkit is a public plugin, so everything in it is published and copied into
the plugin cache of anyone who installs it. It also held personal knowledge:
project context, design logs, portfolio RFCs and coding preferences. Upcoming
skills (`at-sdlc` writing working memory as work proceeds, `at-sleep` distilling
it into knowledge) need a home that is private and organised by project.

### Decision
Two repos:
- **ai-toolkit** (public plugin): `.claude-plugin/`, `skills/`, `agents/`, `docs/`.
- **ai-toolkit-kb** (private): a leveled layout.
  - `knowledge/general/` and `knowledge/projects/<p>/{intent.md,business-logic/,architecture/}`
  - `working-memory/general/{specs,plans,logs}/` and `working-memory/projects/<p>/{specs,plans}/`

Skills locate the private repo through the **AT memory root**: the
`AT memory root:` line in `~/.claude/CLAUDE.md`, else a sibling folder
`ai-toolkit-kb`, else they ask.

### Consequences
- The plugin carries no personal data; installing it is safe for anyone.
- Every project uses the same template, so skills can rely on fixed paths.
- Moving files from working memory into knowledge is deferred to `at-sleep`.
- History of moved files stays in this repo's git log; the new repo starts fresh.

---

## ADR-008: Protect and Index the Knowledge Base

**Date:** 2026-10-10
**Status:** ACCEPTED
**Author:** Team

### Context
The KB is written from many sessions (each project's own), by skills and by
hand. Without enforcement its layout drifts, and without an index it gets
hard to search.

### Decision
- **Rules live in the KB:** `SCHEMA.md` has prose plus a JSON block, and
  `system/kb.py` enforces it: structure, frontmatter (`description`, `updated`,
  `tags`), links and secrets. It also generates a root `INDEX.md` and one per project.
- **Four layers:**
  1. Plugin hooks here guard writes and run post-write lint and re-indexing.
     They are plugin hooks rather than KB-local ones because writes come from
     other projects' sessions.
  2. The KB's pre-commit hook lints and refreshes indexes.
  3. KB CI runs tests and lint, and fails on a stale index.
  4. Skills read SCHEMA before writing.
- **Tags** come from a controlled list; an unknown tag is a warning, not an error.
- **New skills:** `at-search` (read-only, L1 index → L2 files → L3 full text),
  `at-sdlc` (spec-driven, artifacts in working memory), and `at-sleep`
  (fact-check, distill, condense). The last two are drafts.

### Consequences
- The hooks are inert outside the KB and fail open, so a hook bug can't block
  unrelated work. Pre-commit and CI are the hard stop.
- Shell redirects bypass the Claude hooks. Skills are told to use Write and Edit.
- Adding a project is deliberate: it goes into SCHEMA first.

---

## ADR-009: at-sdlc as the Single SDLC Entry Point, Routed Across Skill Libraries

**Date:** 2026-10-10
**Status:** ACCEPTED (narrows ADR-006: superpowers is the default executor, not a hard requirement)
**Author:** Team

### Context
at-build (the superpowers-backed 7-phase workflow) and at-sdlc (spec-driven,
with memory) overlapped. Other skill libraries, such as mattpocock-skills,
cover the same phases and some that superpowers does not.

### Decision
- **at-sdlc 1.0.0 is the SDLC entry point.**
  - **Input:** the project's `intent.md` plus the user's prompts. When intent has
    gaps, it recommends filling them in. If the user declines, it asks one
    targeted question per gap and records the answers in `intent.md`.
  - **Phases:** Align → Spec → Isolate → Plan → Implement → Review → Verify →
    Ship → Close out. It absorbs at-build's gates.
  - **Review:** fresh, non-fork agents challenge assumptions (on the spec before
    approval, and on the diff) and review the code. Findings are settled by evidence.
- **at-build 3.0.0** keeps a one-off loop for work that leaves no decision to
  remember, and escalates to at-sdlc when it does.
- **Routing:** each phase has a default skill (superpowers) and alternates with
  trigger conditions. A row in the KB's `knowledge/general/skill-routing.md`
  overrides the matching row. A missing skill means using an installed
  alternate, else running the phase by hand. The skill recommends plugins and
  never installs them.
- **Forks:** only when routing is not enough. A fork goes in
  `skills/at-<name>/` with an `UPSTREAM.md`, and must have a permissive licence.
  Forks are listed in `docs/forks.md`.

### Consequences
- One place decides process. Libraries can be swapped per phase without
  rewriting the workflow.
- Nothing breaks when a library is missing; the cost is a slower, manual phase.
- Fresh-agent review costs extra tokens per change. That's the price of a
  review that doesn't share the author's blind spots.

---

## ADR-010: One Home for Specs, and a KB That Stays Pushed

**Date:** 2026-10-10
**Status:** ACCEPTED
**Author:** Team

### Context
Superpowers' `brainstorming` and `writing-plans` save to the project repo's
`docs/superpowers/` by default, so at-sdlc specs could end up split between the
repo and the KB. KB commits were also left local, which risks losing memory or
splitting it across machines.

### Decision
- **Spec location:** a user preference in `~/.claude/CLAUDE.md` names the KB as
  the spec and plan location, which superpowers honors. As a backstop,
  `kb_hook.py pre` denies `docs/superpowers/{specs,plans}/` writes in any repo
  whose folder name is a SCHEMA project, and names the KB path to use instead.
- **Sync:** at-sdlc and at-sleep `pull --ff-only` before working and push after
  committing. A SessionStart hook adds a note when the KB has uncommitted or
  unpushed work. It runs local git commands only, no fetch, so session start
  stays fast.

### Consequences
- Untracked projects keep superpowers' default behaviour.
- Pushing goes straight to the private KB's `main`, and CI checks every push.

---

## ADR-011: A Model-Tiered Agent Team for Ports, Held to Behaviour Parity

**Date:** 2026-12-05
**Status:** ACCEPTED
**Author:** Team

### Context
Porting a large codebase (the first case: a ~240k-line JavaScript game to
Unity, for iOS and Steam) is mostly translation with an existing spec: the
source and its tests. Run by one strong model it is slow and spends judgment
tokens on volume. Run by many cheap agents unchecked, it drifts and reports
passes it didn't earn. Float maths also differs across engines, so a port can't
be checked hash for hash.

### Decision
- Ship four plugin agents with pinned models: an Opus `team-lead` that slices,
  dispatches and merges but writes no production code; Sonnet
  `full-stack-developer`s that port one slice each in their own worktree;
  Haiku `junior-engineer`s that only run checks and report; a read-only Fable
  `visionary-strategist`, domain-neutral, that holds the owner's rule that
  outcomes come from mechanisms (a wrong result points to a gap in the
  mechanism and is never patched directly) alongside the project's own
  stated principles.
- Add `at-port-parity`, which runs the team against a three-level parity
  ladder: ported unit tests unchanged, a behaviour oracle compared by
  distribution within statistical tolerance, and look and feel judged by the
  user.
- Merges depend on a junior's run of the checks, never on a developer's report.

### Consequences
- The team lead runs as the main agent (`claude --agent ai-toolkit:team-lead`)
  so HITL calls reach the user; the other three lack the `Agent` tool and can't
  start agents of their own. Developers run in worktrees, which branch from the
  default branch, so finished slices merge there before their dependents start.
- A source without tests or an oracle must get them before the port starts.
- Changing a test, tolerance or baseline, and any deliberate deviation, is a
  user decision recorded in the target's ledger.

---

## Summary Table

| ADR | Title | Decision | Status |
|-----|-------|----------|--------|
| 001 | Monolithic Repository | Use single repo | ⛔ Superseded by 007 |
| 002 | Persistent vs Delta | Separate KB/Memory | ✅ Accepted |
| 003 | Memory Append-Only | Never modify, link new | ✅ Accepted |
| 004 | Skills Marketplace | Published/Draft/Prompts | ✅ Accepted |
| 005 | Workspace Daily Update | High turnover | ⛔ Superseded by 007 |
| 006 | Depend on Superpowers | Require plugin, don't vendor | ✅ Accepted |
| 007 | Private KB Split | Knowledge + working memory in ai-toolkit-kb | ✅ Accepted |
| 008 | KB Protection + Index | SCHEMA + kb.py, plugin hooks, pre-commit, CI; at-search/sdlc/sleep | ✅ Accepted |
| 009 | at-sdlc Entry Point + Routing | Single SDLC, routed phases, fresh-agent review; at-build slimmed | ✅ Accepted |
| 010 | Spec Home + KB Sync | Redirect superpowers specs to KB; pull/push; session status | ✅ Accepted |
| 011 | Port Team + Parity Ladder | Opus lead, Sonnet devs, Haiku juniors, Fable strategist; unit, oracle, experience parity | ✅ Accepted |

---

## Next Steps

### Phase 1: Foundation (Now)
- ✅ Define architecture (Monolithic)
- ✅ Create directory structure
- ✅ Write this decision log
- ⏳ Set up git .gitignore
- ⏳ Initialize CI/CD hooks

### Phase 2: Population (Week 1-2)
- ✅ Add Python standards (at-code.md)
- ⏳ Capture initial feedback
- ⏳ Document first project
- ⏳ Publish first workflow

### Phase 3: Automation (Week 2+)
- ⏳ Add search/indexing
- ⏳ Skill recommendation engine
- ⏳ Memory analytics
- ⏳ Automated migration alerts (Memory → KB)

---

Last Updated: 2026-10-10
