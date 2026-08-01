# Scoring System

Score each dimension from 1 to 10 after the prototype, not before. The score is a compact summary of evidence; the notes are the durable record.

## Category anchors

| Category | A high score means | A low score means | How to judge it |
| --- | --- | --- | --- |
| Innovation | A meaningful capability or workflow shift | Mostly repackaged or incremental behavior | Compare the job, not the feature count, with the baseline |
| Ease of Use | A new user can reach value with little friction | Setup, concepts, or defaults block progress | Time first successful run and note recovery steps |
| Accuracy | Outputs meet the task’s acceptance criteria consistently | Errors or hallucinations require heavy correction | Use a fixed test set and inspect edge cases |
| Reliability | Similar inputs produce dependable runs | Timeouts, flaky integrations, or silent failures recur | Repeat runs and record failure visibility |
| Developer Experience | Clear APIs, SDKs, examples, logs, and local feedback | Integration requires guesswork or brittle workarounds | Implement one small integration from the docs |
| Documentation | Current, discoverable, and honest documentation | Missing, stale, or contradictory guidance | Follow a fresh reader path without private context |
| Pricing Value | Cost matches the value and predictability of the job | Metering, caps, or tiers undermine the use case | Price the actual prototype, including adjacent services |
| Automation Readiness | Fits into repeatable workflows with controls | Useful only as a manual demo or lacks triggers | Test auth, idempotency, retries, and outputs |
| API Quality | Stable primitives, useful errors, limits, and observability | Inconsistent schemas or unclear operational behavior | Build against the API rather than only the UI |
| Community | Helpful users, maintainers, examples, and issue responses | Little help or unresolved recurring problems | Inspect recent issues, discussions, and independent usage |
| Content Potential | A clear, useful, demonstrable angle exists | No new insight beyond a product announcement | Apply the decision framework, not personal excitement |
| Overall Score | Strong fit for the stated job and audience | Poor fit or too many unresolved risks | Make this a reasoned judgment, not a blind average |

### Practical interpretation

- **1–2:** unsuitable for the tested job or not mature enough to recommend
- **3–4:** major friction; useful only for a narrow, tolerant experiment
- **5–6:** viable with stated constraints
- **7–8:** strong fit for the target job
- **9–10:** unusually good for the job, with evidence across edge cases and workflow integration

## Comparing two tools fairly

Use the same task, input set, success criteria, time budget, and environment where possible. Disclose differences such as hosted versus local deployment, free versus paid plan, or model choice. Compare outcomes and operational burden—not the number of checkboxes in a feature matrix.

When a category is not relevant, mark it **N/A** in the notes and explain why; do not quietly turn irrelevance into a perfect score.

## Handling subjective categories

Subjective scores are still testable when the rubric is explicit. For example, “Ease of Use = 8” should point to first-run time, number of confusing decisions, and whether a second person could repeat the setup. If two researchers disagree by more than two points, discuss the evidence and record the disagreement rather than averaging away the reason.

## Avoiding hype bias

Write the failure case before writing the praise. Compare the product to a reasonable baseline. Separate a novel demo from durable utility. Treat launch-day social proof as a discovery signal, not validation. Recheck any claim that depends on current pricing, model availability, quotas, or integrations before publication.

## Illustrative scorecard wording

The following demonstrates the level of specificity expected in a completed scorecard. It is not a recorded product test or benchmark.

| Category | Score | Evidence note |
| --- | ---: | --- |
| Innovation | 8 | Natural-language control reduced orchestration code for exploratory tasks |
| Ease of Use | 7 | First run was quick; debugging required learning provider-specific traces |
| Accuracy | 6 | Good on stable pages, weaker on ambiguous targets |
| Reliability | 5 | Example wording: record repeated timeout behavior and recovery path |
| Developer Experience | 7 | Useful SDK examples and trace output |
| Documentation | 7 | Core path was clear; limits were spread across several pages |
| Pricing Value | 6 | Worth it when engineering time dominates; less attractive for high volume |
| Automation Readiness | 7 | Webhooks and structured results worked in the prototype |
| API Quality | 7 | Predictable request shape and useful errors |
| Community | 6 | Active examples, but some edge cases depended on issue searches |
| Content Potential | 8 | Clear demo and a useful “when not to use it” angle |
| Overall Score | 7 | Strong for exploratory browser workflows, not a universal replacement for deterministic automation |

## Limitations note

End every scorecard with the conditions that could change the conclusion: test date, sample size, unavailable features, untested scale, plan or region constraints, and any reported-but-unreproduced issue.
