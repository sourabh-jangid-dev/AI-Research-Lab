# AI Research Tools Guide

The right research stack depends on the question. Use discovery tools to find candidates, primary sources to verify claims, and small scripts or workflows to measure behavior.

| Category | What it is | What to look for | How to evaluate |
| --- | --- | --- | --- |
| AI coding tools | Editors and assistants that generate, explain, or modify code | Context handling, diff quality, tests, privacy, rollback | Give it a bounded change with existing tests and inspect every diff |
| AI agent tools | Systems that plan and act across tools or the browser | Control, traces, permissions, retries, stop conditions | Test a useful task plus an ambiguous or failing variant |
| AI search and retrieval | Search, crawling, extraction, and grounded-answer systems | Freshness, citations, structured output, corpus control | Ask the same research question and verify source fidelity |
| Browser automation | Tools that operate websites through APIs, DOM, or vision | Stability, auth handling, selectors, replay, human handoff | Repeat a workflow across page changes and record recovery |
| Workflow automation | Connectors and orchestration platforms | Triggers, branching, idempotency, secrets, observability | Build one end-to-end flow with a deliberate failure |
| AI memory tools | Systems that store and retrieve user or task context | Scope, forgetting, retrieval precision, tenancy, privacy | Inspect what is stored, retrieved, and deleted across sessions |
| AI API orchestration | Gateways and routers for models and providers | Compatibility, routing, fallbacks, usage data, latency | Route a fixed test set and compare errors, cost, and behavior |
| Content creation tools | Image, video, voice, writing, and repurposing systems | Control, consistency, export quality, rights, editing loop | Produce a small deliverable with a defined audience and revision |

## Source hierarchy

Use Product Hunt, social feeds, newsletters, and community posts to discover tools and questions. Verify implementation claims against official docs, repositories, changelogs, and a reproducible test. A high number of likes is evidence of attention, not evidence of quality.

## Common evaluation questions

- Can a user understand the permissions and data path before connecting it?
- Does the product expose enough state to debug a bad result?
- Does the workflow degrade gracefully when a model, site, or connector fails?
- What is the human review burden after the AI output?
- Is the cost predictable for the actual volume, not just a single demo?
- Can the user export, delete, or move their data?
