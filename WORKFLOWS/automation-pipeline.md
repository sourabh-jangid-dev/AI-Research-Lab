# Automation Pipeline

Automation should reduce clerical work while preserving human accountability.

```mermaid
flowchart LR
    A[Collect sources] --> B[Normalize claims]
    B --> C[Draft evidence matrix]
    C --> D[Human verifies sources]
    D --> E[Prototype and capture results]
    E --> F[AI suggests score questions]
    F --> G[Human scores and decides]
    G --> H[Draft content brief]
    H --> I[Human fact-checks and publishes]
```

## Good automation candidates

- collect URLs, titles, dates, and changelog entries
- extract repeated fields into a comparison table
- detect conflicting claims or missing source links
- turn test notes into a draft scorecard
- generate format-specific content briefs from an approved verdict

## Guardrails

Keep source URLs attached to claims. Preserve the raw note beside the summary. Require a human to confirm pricing, privacy, safety, reliability, and recommendation language. Never let an automated draft silently upgrade an unverified claim or remove a limitation for tone.
