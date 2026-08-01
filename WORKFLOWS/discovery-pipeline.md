# Discovery Pipeline

Discovery turns a noisy stream of launches and opinions into a short list of candidates worth testing.

```mermaid
flowchart LR
    A[Signals: launches, repos, communities, changelogs] --> B[Capture claim and target user]
    B --> C{Clear job and accessible test?}
    C -->|No| D[Archive with reason]
    C -->|Yes| E[Check novelty and baseline]
    E --> F[Prioritize by decision impact]
    F --> G[Create SCOPE brief]
```

## Procedure

1. Capture the product, source, date, claimed job, and why the signal matters.
2. De-duplicate products that are wrappers, rebrands, or adjacent features unless the workflow difference is material.
3. Filter out candidates without a clear job, inspectable evidence, or a safe test path.
4. Prioritize products where a result could change a real engineering, buying, or content decision.
5. Keep a balanced queue: emerging tools, credible incumbents, open-source options, and manual baselines.

## Prioritization rubric

Give each candidate 1–5 for decision impact, testability, novelty, audience relevance, and evidence availability. A high score earns research time; it does not imply a positive verdict.
