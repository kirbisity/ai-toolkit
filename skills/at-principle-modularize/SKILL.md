---
name: at-principle-modularize
description: Use when designing, splitting or reviewing a system's structure (a game engine, a web service, an app or a tool): module boundaries, layers, APIs, what is engine and what is data, and how UI, harness and services sit around the core.
version: 1.0.0
author: Team
status: published
---

# Principle: Modularize

1. **Generic core, specific data.** The core knows rules, never content. Content is data behind one seam: a new
   level, unit or route is a file, not code.
2. **Layers point one way.** Core ← domain ← UI, harness, services, tools. The core imports nothing above: no UI, I/O,
   clock or platform.
3. **Edges are adapters.** UI, CLI, tests, editors and services wrap the core's API, each swappable alone.
4. **Small, deep APIs.** Few entry points, data in and out, state serializable, side effects at the edges.
5. **Enforce boundaries in code** (module rules, architecture tests), not in docs.
