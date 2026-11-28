# Instant Idea Tester

A system for producing a steady run of small, profitable software products, instead of iterating many times on one.

It finds niche software that already sells through ads in the US, rebuilds it for Korea with Claude, and tests each product with Instagram Reels ads under fixed kill rules. Every idea gets one written spec before anything is built.

## Where things are

| Path | What it holds |
| --- | --- |
| [PLAN.md](PLAN.md) | The system: fixed rules, pipeline, idea filters, verification standard, exit rules, open decisions |
| [AGENTS.md](AGENTS.md) | How an AI agent picks up the pipeline and what it must never do |
| [specs/TEMPLATE.md](specs/TEMPLATE.md) | The spec format every idea must follow |
| `specs/NNN-name.md` | One spec per idea, copied from the template |
| [ideas/LOG.md](ideas/LOG.md) | Every idea considered, so none is shortlisted twice |
| [prompts/](prompts/) | Ready-to-paste prompts that start an agent on a pipeline stage |
| `evidence/NNN-name/` | Screenshots and video that verify each build |

## Status

Plan agreed on 2026-11-28. The first run is a pilot of 2 ideas. No idea has been selected yet.
