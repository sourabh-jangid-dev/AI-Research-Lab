# AI Research Lab

AI Research Lab is a practical, evidence-led system for deciding whether an AI tool deserves your time, budget, workflow, or audience.

It combines source discovery, hands-on testing, competitor comparison, scoring, and content selection. The goal is not to collect launch announcements. It is to answer a harder question:

> Should I use this AI tool for a real job, and can I explain that decision honestly?

## Why this exists

AI products change quickly, while most coverage stops at a feature list or a polished demo. That makes it difficult to distinguish a useful product from an impressive landing page. This lab provides a repeatable research record: what was tested, against what baseline, under which constraints, and with what result.

The repository is useful for:

- AI engineers evaluating APIs, agents, coding tools, and automation platforms
- developers and founders choosing tools for production workflows
- technical creators turning experiments into durable content
- researchers who need a lightweight, auditable evaluation method

## How the lab works

Every investigation follows the SCOPE Framework:

```mermaid
flowchart LR
    A[Search] --> B[Compare]
    B --> C[Observe]
    C --> D[Prototype]
    D --> E[Evaluate]
    E --> F{Worth deeper work?}
    F -->|Yes| B
    F -->|No| G[Record the reason]
    E --> H[Choose the right content format]
```

Search finds candidates and primary sources. Compare establishes a fair baseline. Observe means using the product and reading the uncomfortable details. Prototype tests a small workflow rather than a toy prompt. Evaluate turns evidence into a score, a recommendation, and—when justified—an editorial angle.

## Research Methodology

Each review follows the [SCOPE Framework](FRAMEWORK.md): Search, Compare, Observe, Prototype, and Evaluate. A score summarizes the documented evidence available at review time; it is not a benchmark result. Reviews clearly separate official documentation, community reports, planned validation, and personally reproduced behavior. See [RESEARCH_WORKFLOW.md](RESEARCH_WORKFLOW.md) and [TEST_LOG_TEMPLATE.md](TEST_LOG_TEMPLATE.md) for the evidence standard and test record.

## Repository map

| Path | Purpose |
| --- | --- |
| [FRAMEWORK.md](FRAMEWORK.md) | The SCOPE research method and evidence rules |
| [SCORING.md](SCORING.md) | Twelve-category, 1–10 evaluation model |
| [RESEARCH_WORKFLOW.md](RESEARCH_WORKFLOW.md) | End-to-end operating procedure |
| [CONTENT_DECISION.md](CONTENT_DECISION.md) | Selecting a useful format—or choosing no content |
| [PROMPT_LIBRARY.md](PROMPT_LIBRARY.md) | Prompts for research assistance and critique |
| [TOOLS_GUIDE.md](TOOLS_GUIDE.md) | What to inspect across major AI tool categories |
| [REVIEWS/](REVIEWS/) | Worked reviews of nine representative products |
| [TEMPLATES/](TEMPLATES/) | Reusable investigation and content templates |
| [WORKFLOWS/](WORKFLOWS/) | Focused operating playbooks with automation boundaries |
| [examples/](examples/) | Completed examples showing the expected level of detail |

## Repository Index

| Tool Name | Category | Review Status | Last Reviewed | Overall Score | Review Link |
| --- | --- | --- | --- | ---: | --- |
| Browser Use | Browser agent | Documentation-led; deeper validation pending | 2026-08-01 | 7/10 | [Review](REVIEWS/browser-use.md) |
| Firecrawl | Web data API | Documentation-led; deeper validation pending | 2026-08-01 | 7/10 | [Review](REVIEWS/firecrawl.md) |
| Composio | Agent integrations | Documentation-led; deeper validation pending | 2026-08-01 | 7/10 | [Review](REVIEWS/composio.md) |
| Mem0 | AI memory | Documentation-led; deeper validation pending | 2026-08-01 | 7/10 | [Review](REVIEWS/mem0.md) |
| OpenRouter | Model routing | Documentation-led; deeper validation pending | 2026-08-01 | 7/10 | [Review](REVIEWS/openrouter.md) |
| Cursor | AI code editor | Documentation-led; deeper validation pending | 2026-08-01 | 8/10 | [Review](REVIEWS/cursor.md) |
| Continue | Configurable AI coding | Documentation-led; deeper validation pending | 2026-08-01 | 7/10 | [Review](REVIEWS/continue.md) |
| Lovable | AI app builder | Documentation-led; deeper validation pending | 2026-08-01 | 7/10 | [Review](REVIEWS/lovable.md) |
| Bolt | AI app builder | Documentation-led; deeper validation pending | 2026-08-01 | 7/10 | [Review](REVIEWS/bolt.md) |

The canonical at-a-glance list is [REVIEW_INDEX.md](REVIEW_INDEX.md).

## Recently Reviewed

On 2026-08-01, the documentation and official release-note links for the complete initial review set were refreshed. The latest work is source verification, not a claim of hands-on validation. The next research cycle should prioritize Browser Use, Firecrawl, and Cursor because their workflows are readily testable with bounded public fixtures.

## Research philosophy

1. **Primary sources first.** Product docs, changelogs, API references, repositories, and pricing pages establish what a product claims to do.
2. **Claims are not evidence.** A feature is not useful until it survives a realistic test with observable output.
3. **The baseline matters.** Compare against the tool a reader would reasonably use today—not a straw man.
4. **Limitations are findings.** Missing permissions, latency, brittle setup, and confusing pricing are part of the product experience.
5. **Scores are compressed evidence.** A number is only useful when the notes explain the conditions behind it.
6. **Freshness is explicit.** Reviews record a test date and identify details that must be rechecked before publication.

## Freshness Policy

Reviews are maintained as dated research records, not evergreen marketing summaries.

- Recheck product-critical claims—pricing, plans, model or provider support, integration availability, limits, deployment behavior, and security statements—before publishing or acting on a recommendation.
- Refresh a review when a release changes its verdict, when its last review date exceeds 90 days, or when a reader reports a reproducible contradiction.
- Preserve the prior conclusion until fresh evidence supports a change; do not silently rewrite history.
- Update `Last Reviewed`, `Review Status`, `Product Version`, `Confidence Level`, the Evidence section, and [REVIEW_INDEX.md](REVIEW_INDEX.md) in the same change.
- Use [TEST_LOG_TEMPLATE.md](TEST_LOG_TEMPLATE.md) for a personal test. Only then may a review carry the `✓ Personally Tested` label.

## Scoring at a glance

Tools are scored from 1 to 10 across Innovation, Ease of Use, Accuracy, Reliability, Developer Experience, Documentation, Pricing Value, Automation Readiness, API Quality, Community, and Content Potential. Overall Score is a judgment across those dimensions, not a mechanical average. See [SCORING.md](SCORING.md) for anchors, weighting guidance, and a filled example.

## Writing a review

Start with a concrete job: “extract structured data from 100 pages,” “route model calls across providers,” or “ship a small internal dashboard.” Record the setup, input, expected behavior, actual behavior, and failure modes. Then use the review format in [TEMPLATES/review-template.md](TEMPLATES/review-template.md). A strong review lets a reader reproduce the important conclusion without trusting the author’s enthusiasm.

## Content decisions

Research and content are separate decisions. A product can be valuable but visually uninteresting, or novel but not useful enough to recommend. [CONTENT_DECISION.md](CONTENT_DECISION.md) maps evidence to formats such as a Reel, long-form video, technical post, newsletter, GitHub write-up, or no content.

## Automation with a human boundary

Automation can collect changelog entries, normalize feature claims, draft comparison tables, and flag contradictions. It should not silently decide that a product is reliable, safe, or worth recommending. The [human review loop](WORKFLOWS/human-review-loop.md) defines what must remain attributable to a human test.

## Roadmap

- Add dated benchmark fixtures for common workflows such as browser tasks, extraction, coding assistance, and model routing.
- Add a small machine-readable scorecard schema so reviews can be queried without replacing their narrative context.
- Track review freshness and changed claims through changelog-based rechecks.
- Publish more negative case studies where a tool looked promising but failed the prototype.

## Contributing

New reviews, corrections, test cases, and workflow improvements are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. In short: cite primary sources, disclose test conditions, compare fairly, and make the reader’s decision easier.

## License

MIT. See [LICENSE](LICENSE).
