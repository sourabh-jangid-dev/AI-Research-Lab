# Prompt Library

These prompts are research assistants, not substitutes for source reading or hands-on testing. Give the model the source text, links, or test notes it is allowed to use, and ask it to label uncertainty.

## Summarize documentation

```text
You are reviewing documentation for [tool] for the job [job]. Using only the supplied text:
1. Summarize the user journey from setup to first successful result.
2. List prerequisites, permissions, limits, and failure behavior.
3. Separate documented facts from reasonable inferences.
4. Quote no more than short phrases; link each important claim to its source section.
5. End with three questions a hands-on test must answer.
```

## Extract features

```text
Extract the capabilities relevant to [workflow] from the supplied sources. Return a table with:
capability, user outcome, required plan/integration, evidence source, and confidence.
Do not infer a capability from marketing language alone. Mark missing information as unknown.
```

## Competitor analysis

```text
Compare [tool A], [tool B], and [baseline] for [job]. Use the same criteria: setup effort,
output quality, reliability, integrations, API ergonomics, operational visibility, cost model,
and failure recovery. Identify where the comparison is not apples-to-apples. Do not declare a
winner until you state which user and constraint the recommendation serves.
```

## Find differentiators

```text
From these product notes and competitor notes, identify at most five differentiators that are
observable in a workflow. For each, explain whether it is genuinely distinct, merely better
packaging, or an unverified claim. Suggest one decisive test per differentiator.
```

## Find hidden features and limits

```text
Read the supplied docs, changelog, issue excerpts, and community notes as an investigator.
List capabilities, defaults, quotas, permissions, edge cases, and failure modes that a first-time
reader could easily miss. Label each item Documented, Reported, or Unverified; never upgrade a
reported issue into a fact.
```

## Find content angles

```text
Given this completed research, propose five content angles. Each must name a real audience,
decision, evidence, limitation, and suitable format. Reject generic “what is [tool]?” angles.
Rank by usefulness first, novelty second, and visual appeal third.
```

## Check whether a tool is overhyped

```text
Act as an adversarial reviewer. For each major product claim, ask what evidence would be needed,
what a reasonable baseline would achieve, and what failure would change the recommendation.
Highlight demo conditions, omitted costs, human cleanup, and claims that are technically true but
likely to mislead a buyer. Use cautious language when evidence is incomplete.
```

## Write a concise review

```text
Using the supplied evidence, write a 500-word review for [audience]. Include the job tested,
baseline, strongest result, most important limitation, who should use it, who should avoid it,
and a conditional verdict. Keep Observed, Documented, and Reported claims distinct. Do not invent
pricing, benchmarks, integrations, or current availability.
```

## Turn research into a Reel script

```text
Turn these research notes into a 45–60 second Reel brief. Provide: hook, visual setup, one
realistic demo beat, the surprising finding, the caveat, and closing line. The script must not
claim that a prototype proves production reliability. Make the audience decision explicit.
```
