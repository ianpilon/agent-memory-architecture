# Agent Memory Architecture

> **Part of my memory work:** [Start here](https://ianpilon.github.io/memory/) · [1 · Idea](https://memory-as-construction-site.vercel.app) · **2 · Blueprint** (this repo) · [3 · Build](https://ianpilon.github.io/hermes-foundational-memory/) · [Picture](https://ianpilon.github.io/agent-memory-architecture/living-loop.html) · [Playground](https://ianpilon.github.io/memory-field-notes/)

A reference architecture for AI agent memory where the agent **persists**, not just retrieves. Five engineering layers, each mapped to a source lineage and a build-feasibility verdict, plus a companion mental model that shows the layers working as a closed loop.

The thesis it is built on: *memory is not storage to be retrieved; it is the active process an agent navigates to persist across time.*

[![The construction loop: one function, two substrates](docs/construction-loop.png)](https://ianpilon.github.io/agent-memory-architecture/construction-loop.html)

The construction loop visualizes the central thesis: the same four-phase process (encode, consolidate, reconstruct, synthesize) runs in a brain and in an engineered agent. Biological memory and AI memory differ at the **substrate**; they share the **function**. See it live: [construction-loop.html](https://ianpilon.github.io/agent-memory-architecture/construction-loop.html).

## Live pages

- **Five-layer architecture:** https://ianpilon.github.io/agent-memory-architecture/
- **Living-loop mental model:** https://ianpilon.github.io/agent-memory-architecture/living-loop.html
- **Living loop, v2 (reservoirs):** https://ianpilon.github.io/agent-memory-architecture/living-loop-v2.html
- **Construction loop:** https://ianpilon.github.io/agent-memory-architecture/construction-loop.html
- **Ecosystem map:** https://ianpilon.github.io/agent-memory-architecture/ecosystem.html

## The five layers

| Layer | Capability | Source lineage | Verdict |
|---|---|---|---|
| 1 | Hierarchy and goal-filtering | Conway (working-self + autobiographical KB) | Shippable today |
| 2 | Active reinterpretation on retrieval | Levin (bowtie) | Buildable, recipe now published |
| 3 | Salience and emotional weighting | Damasio + Conway | Scoring trivial, wiring hard |
| 4 | Narrative layer and co-emergent self-model | Bruner + Klein/Nichols | Research frontier |
| 5 | Substrate flexibility | Levin (polycomputing + no-single-substrate) | Blocked on substrate |

The bottom line: layers 1 through 3 are an engineering project; layer 4 is a research bet; layer 5 is the honest unknown, blocked not on effort but on whether any engineered substrate can hold Levin's claim.

## Sources

Derived from the [Memory as Construction](https://github.com/ianpilon/memory-as-construction-site) wiki, which synthesizes:

- **Conway (2005)** — the Self-Memory System (psychology)
- **Levin (2024)** — self-improvising, substrate-agnostic memory (biology)
- **Youssef (2026)** — five principles AI memory lacks, via Conway, Damasio, Bruner, Klein & Nichols (engineering principles)
- **Xu et al. (2026) / NapMem** — memory as a structured action space, the first *measured* engineering source; it corroborates layers 1 and 2 with a published GRPO training recipe and sharpens (without resolving) the layer 5 question
- **Bongard & Levin (2023) / polycomputing** — the dedicated source for substrate flexibility; closes the open question of whether the Levin layer is reachable in engineered systems

Verdicts are a read of 2026 tooling, not a spec.

## This repo

A two-page published document, served by GitHub Pages from `main`. No build step.

- `index.html` — the five-layer architecture, data-flow diagrams, and the verdict ledger
- `living-loop.html` — the same system drawn as a closed loop a self is reconstructed on
- `living-loop-v2.html` — a second version of the loop drawn over reservoirs (moved here from the old memory-living-loop repo)
- `construction-loop.html` — the function-level construction process (encode, consolidate, reconstruct, synthesize) lined up against its biological and engineered substrates; the visual of the "functionally homologous, materially different" thesis
- `ecosystem.html` — the provenance map: how all seven sources flow through the synthesis into the derived artifacts
