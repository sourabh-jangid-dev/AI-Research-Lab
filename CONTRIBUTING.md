# Contributing

Contributions should make an AI-tool decision easier for the next reader. A new review, correction, benchmark, source, or workflow improvement is welcome when it is specific, reproducible, and honest about uncertainty.

## Adding a review

1. Copy [TEMPLATES/review-template.md](TEMPLATES/review-template.md).
2. Define the job, audience, baseline, test date, environment, and success criteria.
3. Read primary documentation and cite the relevant pages.
4. Run a bounded prototype and record at least one edge case or failure mode.
5. Complete the scorecard and content decision separately.
6. Put the finished review in `REVIEWS/` using a short lowercase filename.

## Quality expectations

- Distinguish Observed, Documented, and Reported claims.
- Avoid false precision for pricing, limits, benchmarks, and availability that may change.
- Name who should avoid the product, not only who benefits.
- Compare with a credible alternative or explain why a comparison is not meaningful.
- Include enough setup detail for the important conclusion to be reproduced.
- Remove credentials, private data, and proprietary test material.

## Style rules

Use clear headings, short paragraphs, tables where they clarify repeated fields, and calm language. Prefer “in this test” to universal claims. Use Mermaid for workflows and decision trees when a diagram reduces ambiguity. Do not use filler, hype, fake quotes, or unsupported superlatives.

## Fair comparisons

Keep the task, inputs, time budget, and success criteria aligned. Disclose plan, model, region, deployment, and integration differences. A comparison is allowed to end in “it depends” when it tells the reader exactly what it depends on.

## Useful pull requests

The PR description should state the decision the change improves, summarize evidence, list files changed, and note what was not tested. Keep a PR focused. If a product detail is time-sensitive, include the source date and a recheck note.

## Review checklist

- [ ] Links resolve and point to the intended source.
- [ ] Mermaid diagrams render as fenced `mermaid` blocks.
- [ ] No secrets, private user data, or generated filler are included.
- [ ] Review follows the common section order.
- [ ] Score notes support the numbers.
- [ ] Final verdict includes conditions and limitations.
