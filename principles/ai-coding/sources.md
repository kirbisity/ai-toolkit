---
description: The talks behind the AI-coding principles, with each speaker's standing and bias
updated: 2026-12-06
tags: [principles, ai]
---

# Sources

The principle files cite these talks by speaker name.

| Speaker | Talk | Standing | Bias |
|---|---|---|---|
| Lauren Tan | [All Code Is Slop (Except Mine)](https://www.youtube.com/watch?v=O_zcc6Xl12g), 2026-11 | Runs agent-driven work on SpaceXSI's Grok Bot team. Reports 11,000 PRs a month at a 0.5% revert rate. | Her numbers are self-reported. She promotes Cursor agents and her pstack plugin. |
| Jason Liu | [Execution Is Free. How Ambitious Are You?](https://www.youtube.com/watch?v=bFcob2p6u3A), 2026-11 | On OpenAI's developer experience team. The talk is about mindset, not tools. | Works at OpenAI and mentions Codex. |
| Dex Horthy | [No Vibes Allowed](https://www.youtube.com/watch?v=rmvDxxNubIg), 2025-12 | Builds agents at HumanLayer. Popularised "context engineering". | HumanLayer sells tools for this workflow. |
| Matt Pocock | [Full Walkthrough: Workflow for AI Coding](https://www.youtube.com/watch?v=-QFHIoCo-Ko), 2026-04, and [mattpocock/skills end-to-end](https://www.youtube.com/watch?v=M6mYodf0dJM), 2026-07 | Independent teacher. Author of the mattpocock/skills repo (about 165K stars). | Sells courses. The second video is a tutorial for his own repo. |
| Lydia Hallie | [Rethinking Claude Code Best Practices](https://www.youtube.com/watch?v=vlfCjWuv4es), 2026-11 | On Anthropic's Claude Code team. | First-party: she promotes her own team's tool and models. |
| Ross Cefalu and Dex Horthy | [Stop Prompting, Start Delegating](https://www.youtube.com/watch?v=OU0iA4Xo3Xw), 2026-12 | Cefalu is on Factory's technical staff; Horthy now works with Factory. Reports from running orchestrated agents on real features. | Product demo for Factory Work Streams. |
| Itamar Friedman | [Should This Merge?](https://www.youtube.com/watch?v=u97zh6Rx8to), 2026-12 | Qodo, which builds AI code review. | Demos Qodo's merge-risk feature; his 30% figure is an estimate. |
| Natalie Serrino | [What Will You Build When AI Is 10x Faster?](https://www.youtube.com/watch?v=5cLSqc4i3WY), 2026-12 | Co-founder of Gimlet Labs, an inference cloud. | Sells the fast inference she argues for; mostly about hardware, with little on coding practice. |
| Sydney Runkle | [Proactive Agent Engineering](https://www.youtube.com/watch?v=cjiIvQqN5eI), 2026-11 | LangChain; runs internal agents used by hundreds of staff. | Recommends LangChain's platform. |
| CJ Avilla | [Machine Trust](https://www.youtube.com/watch?v=_uyN-ie7L9g), 2026-12 | Anthropic. Grounds trust in published research (Mayer et al., Zucker, Lee & See). | First-party: promotes Claude Managed Agents. Same company as Hallie. |

## Weighting

- Every talk counts once, whatever its date. The five December 2026 talks
  were added later, so they add evidence to the existing principles rather
  than reorder them. A principle moves only if the evidence across all the
  talks supports it.
- All five later talks come from vendors demoing their own products, with
  low like rates (0.6–1.1%) and few views at the time. Their product
  features are not principles; only the practice behind them is used.
- Talks from the same company count as one voice where they agree: Hallie
  and Avilla (Anthropic), and Horthy's two talks.

## How the talks relate

- They agree on most points. Agents are now strong; the limits are context, checks, safety and human judgement.
- Horthy and Pocock both cover context limits. Pocock credits the "smart zone" idea to Horthy.
- Tan, Hallie and Pocock all cover verification, from three angles: the codebase, the harness and tests.
- Liu is the only one on taste and ownership. His talk has the least tool detail.
- The later talks converge on one point the earlier ones raised only in passing: once agents produce more than people can read, human attention is the bottleneck. Friedman, Cefalu, Avilla and Runkle each answer it differently (risk lanes, readable PRs, offline session review, a review inbox). It is folded into [Review fresh, scaled to risk](review-fresh-scaled-to-risk.md).
- Pocock, Hallie, Runkle, Avilla, Friedman and Cefalu all widen agent autonomy step by step on evidence. That is the one new principle, [Earn autonomy with evidence](earn-autonomy.md).
- Serrino's talk adds only that loop speed matters; it is cited once.
