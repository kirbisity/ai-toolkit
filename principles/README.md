# Principles

Short articles on why the skills work the way they do. Each file holds one
principle: the principle in one sentence, why it holds, the evidence by
source, and which skill carries it. The skills say *what to do*; these say
*why*.

## AI coding

From eleven talks given in 2025–26: Lauren Tan, Jason Liu, Dex Horthy, Matt Pocock (two talks), Lydia Hallie,
Ross Cefalu with Dex Horthy, Itamar Friedman, Natalie Serrino, Sydney Runkle and CJ Avilla.
See [sources](ai-coding/sources.md) for each speaker's standing and bias, and how the talks are weighted.

**Short version:** [AI coding best practices](ai-coding/best-practices.md), all eleven on one page, ranked by importance.

| # | Principle | Carried by |
|---|---|---|
| 1 | [Context is scarce](ai-coding/context-is-scarce.md): keep each session small, and restart from a short handoff instead of correcting again. | at-context-budget, at-port-parity |
| 2 | [The human owns the thinking](ai-coding/human-owns-the-thinking.md): reach a shared understanding, then review the research and the plan, not every line. | at-sdlc (Align) |
| 3 | [Slice vertically](ai-coding/slice-vertically.md): thin slices that cross every layer, sized to one session, tagged AFK or HITL. | at-sdlc (Plan) |
| 4 | [Encode corrections in code](ai-coding/encode-corrections-in-code.md): a correction becomes a lint rule, type or test; prose is for judgement. | at-code, at-port-parity |
| 5 | [The codebase is the prompt](ai-coding/codebase-is-the-prompt.md): clean patterns, deep modules, and interfaces you design yourself. | at-code, at-port-parity |
| 6 | [Feedback loops set the ceiling](ai-coding/feedback-loops-set-the-ceiling.md): pass/fail checkpoints, hooks that exit 2, CI as the gate. | at-build, at-unattended-run, at-port-parity |
| 7 | [Review fresh, scaled to risk](ai-coding/review-fresh-scaled-to-risk.md): a fresh-context review in two passes, and human review sized to the risk, because human attention is the bottleneck. | at-sdlc (Review), at-port-parity |
| 8 | [Guard by reversibility](ai-coding/guard-by-reversibility.md): let undoable mistakes through; block irreversible ones with the system. | at-unattended-run |
| 9 | [Earn autonomy with evidence](ai-coding/earn-autonomy.md): start narrow and supervised, widen scope as the record shows it is safe, shrink it when it isn't. | at-unattended-run (partly) |
| 10 | [Taste is vocabulary](ai-coding/taste-is-vocabulary.md): name the flaw in the craft's own terms, and own what you ship. | at-game-design |
| 11 | [Code is the truth](ai-coding/code-is-the-truth.md): docs drift, so trust the code and tests once work ships. | at-sdlc, at-sleep |
