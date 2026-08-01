# Content Decision Framework

The output of research is not automatically content. Select the format that best communicates the useful finding to the audience that can act on it.

## Criteria

Score each from 1 to 5 and write one sentence of evidence:

| Criterion | Strong signal |
| --- | --- |
| Novelty | The test reveals a capability, limitation, or workflow most coverage misses |
| Usefulness | The result changes a real tool or process decision |
| Visual impact | The behavior can be understood quickly on screen |
| Practical demo potential | A safe, repeatable prototype can show the claim |
| Audience interest | The audience has a recognizable pain point |
| Uniqueness | The angle is specific rather than “tool overview” |
| Ease of explanation | The idea survives a concise explanation without misleading simplification |
| Pain-point fit | It removes meaningful time, cost, or complexity |
| Coverage gap | Existing coverage leaves an unanswered question |

## Format matching

| Format | Best when | Typical angle |
| --- | --- | --- |
| Instagram Reel | The result is visual, surprising, and explainable in under a minute | “Watch this workflow recover from a messy input” |
| YouTube video | Setup, comparison, or tradeoffs need depth | “A real task across three browser agents” |
| LinkedIn post | A professional lesson or implementation tradeoff is the point | “What this API changes in an internal workflow” |
| X/Twitter thread | The investigation has a sequence of sharp findings | “Seven things the docs do not tell you” |
| Newsletter | Context, caveats, and a considered recommendation matter | “What I would use, and what I would not” |
| GitHub write-up | Reproducibility and implementation detail are the value | “Benchmark harness and observed results” |
| No content | The result is weak, stale, derivative, or unsafe to simplify | Record the reason and move on |

## Decision tree

```mermaid
flowchart TD
    A[Research complete] --> B{Solves a real pain point?}
    B -->|No| Z[No content: archive the finding]
    B -->|Yes| C{Distinctive evidence or angle?}
    C -->|No| Z
    C -->|Yes| D{Strong visual demo?}
    D -->|Yes| E{Can it be explained safely in under a minute?}
    E -->|Yes| R[Reel]
    E -->|No| V[YouTube video]
    D -->|No| F{Does implementation detail matter?}
    F -->|Yes| G[GitHub write-up or newsletter]
    F -->|No| H{Is there a crisp professional lesson?}
    H -->|Yes| L[LinkedIn post or X thread]
    H -->|No| N[Newsletter with context—or no content]
```

## Angle test

Complete this sentence before scripting:

> After this piece, the viewer will know **[specific decision]** because the test showed **[specific evidence]**, including **[important limitation]**.

If the sentence only says the product has a feature, the angle is not ready.
