# Research Workflow

This is the operating procedure for a new investigation. It is intentionally lightweight: enough structure to preserve rigor without turning a small experiment into a committee process.

## 1. Frame the job

Write one sentence using this form:

> For **[user]**, evaluate **[tool]** for **[job]** against **[baseline]**, with success defined as **[observable outcome]**.

Add constraints: data sensitivity, budget, latency, deployment, integrations, and acceptable manual review.

## 2. Build the evidence pack

Collect the official product page, documentation, pricing or usage model, changelog, repository if public, and two or three independent discussions. Label every claim as Observed, Documented, or Reported.

## 3. Design the smallest decisive test

Choose a test that can falsify the product’s central promise. Define inputs, expected outputs, pass conditions, number of repetitions, and what counts as manual cleanup. A narrow but honest test is more valuable than a broad tour.

## 4. Run, log, and repeat

Record environment, date, account tier, model or provider, setup time, run duration, output quality, errors, and recovery. Repeat enough to detect flakiness. Save artifacts that a reader can inspect without exposing secrets or private data.

## 5. Prototype the workflow

Connect the product to the adjacent systems that create its claimed value. Confirm that auth scopes are understandable, outputs are structured, failures are visible, and a human can intervene. A prototype should answer “would I put this in a small internal workflow?”

## 6. Score and decide

Complete the [scorecard](SCORING.md), write the strongest counterargument to your own verdict, and select a content format only after the practical recommendation is clear.

## 7. Publish with freshness cues

Include the test date and a short “recheck before use” note for unstable details. Link official sources. Update the review when a changed claim affects the recommendation, not merely whenever the product ships a cosmetic release.

## Quality gates

Before publication, ask:

- Could another researcher reproduce the key test?
- Is the baseline credible and clearly described?
- Did the review name at least one meaningful failure mode?
- Are pricing and availability statements appropriately qualified?
- Does the content angle teach a decision, rather than repeat a launch message?
