# The SCOPE Framework

SCOPE is a five-stage method for turning an AI product claim into a decision backed by evidence:

| Stage | Question | Output |
| --- | --- | --- |
| **S — Search** | Is this product relevant enough to investigate? | Candidate brief and source list |
| **C — Compare** | What is the fair baseline? | Competitor matrix and test plan |
| **O — Observe** | What happens when we inspect and use it? | Evidence log and limitation list |
| **P — Prototype** | Does it work in a real workflow? | Small workflow result |
| **E — Evaluate** | Is it useful, differentiated, and worth covering? | Scorecard, verdict, and content decision |

## S — Search

Search is not a popularity contest. Start with a job to be done, then look for tools that may change the way that job is performed.

Useful sources include Product Hunt, GitHub, Reddit, X, Hacker News, official blogs, specialist newsletters, product pages, changelogs, and documentation. Use social sources to discover leads and user pain; use first-party documentation and a hands-on test to verify claims.

For each candidate, capture:

- the problem it claims to solve
- the intended user and workflow
- the product’s maturity signals: release cadence, docs, examples, support, and issue activity
- the strongest competing approach already available
- one reason the investigation could change a reader’s decision

Reject candidates that have no clear job, no accessible way to test them, or no meaningful difference from the baseline.

## C — Compare

Comparison prevents a review from becoming a product tour. Identify two or three credible alternatives, including the obvious manual or open-source option where relevant.

Compare the dimensions that affect adoption:

- pricing and what is actually included
- core features and important exclusions
- target audience and required expertise
- integrations, permissions, and deployment model
- API quality, limits, observability, and error handling
- open source versus closed source tradeoffs
- performance, reliability, and setup effort

Build the test plan before using the tool. Keep inputs, success criteria, and time budget close enough that the comparison remains fair.

## O — Observe

Observation combines documentation reading with deliberate use. Follow the happy path once, then probe the edges:

- What happens with malformed or incomplete input?
- Are errors actionable, retryable, and visible?
- Which capabilities are gated by a plan, region, model, or integration?
- Do examples match the current API?
- What do GitHub issues and community discussions reveal about recurring friction?
- Which marketing claims are technically true but practically misleading?

Record evidence as facts, not impressions. “The run stopped after a permission error and did not expose the missing scope” is more useful than “permissions felt bad.”

## P — Prototype

Create a small, real workflow with a bounded success criterion. Examples include extracting structured data into a reviewable file, routing a support request to Slack, creating a GitHub issue from an email, or grounding an answer in a controlled document set.

Connect the tool to services such as n8n, Slack, Notion, Google Drive, GitHub, or Gmail when that connection is part of the intended value. Measure setup time, happy-path result, recovery from failure, and the amount of manual cleanup required.

A prototype is not a production certification. It is a fast test of whether the product’s claimed value survives contact with a real workflow.

## E — Evaluate

Use [SCORING.md](SCORING.md) to score the product and write a verdict that states who should use it, who should avoid it, and under what conditions the recommendation changes.

Then decide whether the research deserves a format using [CONTENT_DECISION.md](CONTENT_DECISION.md). A strong content decision names the evidence-led angle, not just the product name.

## Evidence standard

Use three labels in notes:

- **Observed:** directly reproduced during the test.
- **Documented:** stated in official documentation or a first-party source.
- **Reported:** found in community discussion or a secondary source and not yet reproduced.

Never present a Reported claim as an Observed result. Include a test date, environment, plan or model used where relevant, and the source URL in the working notes or published review.
