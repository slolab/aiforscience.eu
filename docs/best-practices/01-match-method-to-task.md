---
title: Match the method to the task; do not default to an agent or a frontier LLM
nav_title: "Match the method to the task"
practice_id: BP-01
status: reviewed
first_added: 2026-07-27
last_reviewed: 2026-09-16
endorsed_by: []
sources:
  - ref: library/ref-anthropic-building-effective-agents-2024.md
    locator: "simplest solution; workflows vs agents; latency and cost trade-off"
    note: "Prefer the simplest solution; use workflows for well-defined tasks and agents only when flexibility is needed at scale; agents trade latency and cost for performance. Vendor-primary grounding."
  - ref: library/ref-kapoor-agents-that-matter-2024.md
    locator: "cost-controlled evaluation; agents needlessly complex and costly"
    note: "Under cost-controlled evaluation, state-of-the-art agents are needlessly complex and simple baselines can match them."
  - ref: library/ref-bucher-fine-tuned-2024.md
    locator: "fine-tuned smaller models beat zero-shot frontier models on classification"
    note: "A specialized smaller model can beat a general frontier model on a well-defined task."
  - ref: library/ref-kapoor-narayanan-leakage-2023.md
    locator: "leakage produces over-optimistic, non-reproducible results"
    note: "Misapplied models produce over-optimistic, non-reproducible results across many fields."
  - ref: library/ref-walters-wilder-2023.md
    locator: "55% (GPT-3.5) / 18% (GPT-4) of citations fabricated"
    note: "A concrete failure mode of using a frontier model where a retrieval method fits."
  - ref: library/ref-chen-chatgpt-drift-2023.md
    locator: "GPT-4 prime-number accuracy 84% (March 2023) to 51% (June 2023) under the same service name"
    note: "Measured the same hosted model service changing behaviour within months, so a hosted frontier model is a dependency the adopter does not control and a validated workflow can need revalidation."
  - ref: library/ref-jrc-ai-in-science-2025.md
    locator: "AI as a tool in science"
    note: "AI framed as a tool in science, a chosen instrument rather than a default."
  - ref: library/ec-expert-forum-2026.md
    locator: "§3.2.3 p.21 domain-specific systems outperform general models within their domains"
    note: "Domain-specific systems can outperform general-purpose models within their domains at far lower cost (§3.2.3), qualified by the report's caution that demand for smaller models is uncertain and that non-frontier access is an imperfect substitute for frontier access."
  - ref: library/mit-genai-divide-2025.md
    locator: "§4.3 p.13 task type, not model capability, decides fit"
    note: "Enterprise field evidence that task type, not model capability, decides fit: users prefer AI for simple work but humans by 9-to-1 for complex or long-term work (§4.3, pg. 13). Out-of-domain business report; cited as external context."
  - ref: library/expectation-realisation-gap-2026.md
    locator: "Heterogeneity as the default; controlled trials on miscalibrated, task-dependent benefit"
    note: "Review of controlled trials finding that forecast gains from agentic tools are miscalibrated and heterogeneous: constrained tasks sped up while expert high-context work was slowed, so method fit is decided per task and per user rather than by an average gain. Downweighted external context; the author is a contributor to this record."
  - ref: library/era-living-guidelines-genai-2026.md
    locator: "§1 principles, p. 4; §2 recommendation 5, p. 6 (fourth version)"
    note: "Researchers evaluate whether and which AI tool is suited to the intended task (bp1-a1). Non-binding."
layer: Method
hitl: n/a
tags: [practitioner, provider, reviewed]
comments: true
---

<!-- BP_TITLE -->
<!-- The H1 above is generated from this page's frontmatter title by hooks/bp_pages.py. Edit `title:`, not here. -->

## Practice

<div class="afs-practice" markdown>

- First decide whether the task at hand requires an [agent](../glossary.md#agent).
- Choose the method that fits the task; an agent or a frontier language model is one option among several.
  { #bp1-a1 }
- Prefer scripts, pipelines, workflows, and smaller models (often cheaper, faster, explainable, and more maintainable).
  { #bp1-a2 }
- Agentic autonomy earns its cost when the task needs flexible, model-driven decisions at scale.
  { .afs-practice__pivot #bp1-a3 }
- Add complexity only when a simpler approach falls short.
- Where a specialized method works, using a frontier model introduces avoidable failure modes.
  { #bp1-a4 }

</div>

=== "For practitioners"

    Before reaching for an agent, ask whether a script, a fixed workflow, or an existing specialized model already does the job as well or better.
    Keep the frontier model for the open-ended, judgement-heavy steps where its flexibility is the point.
    A method that fits the task is usually cheapest to run and easiest to reproduce, and it does not change under you when a provider updates its model.

=== "For providers"

    Expose deterministic operations and specialized models as first-class tools.
    Incentivise the use of classical workflows where they are well established and functional.
    Do not assume every capability should be reached through a general model; the same demand-and-importance logic that governs where to invest in agent interfaces ([BP02](02-default-to-agent-accessibility.md)) applies to method choice.

=== "For governance"

    Fund method choice and evaluation, not model spend.
    "Total token spend" is not a useful productivity metric.
    The goal is the cheapest reliable method that meets the need; defaulting to frontier models raises cost and reproducibility risk without a matching gain.
    Support the evaluation that tells adopters when a simpler method suffices.

## Reasons

An agent is a general instrument, and general instruments are rarely the most efficient way to do a fixed job.
Vendor engineering guidance is explicit: start with the simplest approach, and add agentic complexity only when a task needs flexible, model-driven decisions at scale.
Agents trade latency and cost for that flexibility.
A hosted frontier model is also a dependency the adopter does not control: the provider can retire or change the version, and its behaviour can shift even under the same version name (model drift).
A workflow validated on the old behaviour then has to be revalidated, with no way to reproduce the original run.
When real cost is measured, complex agents often fail to beat simple baselines.
On well-specified tasks, a specialized or fine-tuned model can be more accurate than a larger general model, at a fraction of the cost.
The reverse choice has a record of concrete harm in science: a frontier model asked to supply references fabricates a large share of them, and treating a model as a scientific instrument without method rigour produces over-optimistic results that do not reproduce.
You cannot pick the right method without first understanding the task.
Understanding the task includes understanding the net benefit expected from it.
Controlled trials show forecast gains from agentic tools are frequently miscalibrated and vary by task and user, so state the expected benefit against a baseline with human oversight cost deducted, then measure the realised outcome against it.

## Examples

- A team needs to extract one field from a fixed report format every week; a short parser does it deterministically, and the agent that was drafted for the job would have cost more and varied run to run.
- A bulk record-matching job is sent through a frontier model rather than a matching routine; it runs up about $1.8 million in tokens, ends 860% over its budget, and never ships.
  From a [reported corporate case](../library/ref-amazon-ai-cost-overruns-2026.md), not a scientific one, but the method choice is the one any large curation or record-linkage task presents.
- A group classifying thousands of records fine-tunes a small model on labelled examples; it beats a zero-shot frontier model on their data and runs on their own hardware.
- A literature step genuinely needs open-ended judgement across messy sources, so an agent is the right tool; the routine lookups it depends on are exposed as deterministic tools it calls rather than reasons about.
- A scientist asks a chat model for supporting references and pastes them into a manuscript; several do not exist, a failure that a bibliographic search against a real index would not have produced.
- A scientist uses a literature agent that is validated against a real index to autonomously find evidence for their opinion piece. The cited papers really exist, but on review, it becomes clear that the agent only read the abstracts of the papers, citing works for sentences they do not really support. The opinion piece is rejected.
- A pipeline reports strong accuracy that collapses on re-run because the model was applied where the evaluation leaked; a simpler method with proper train/test separation would have been both honest and reproducible.
- A group expects a large speedup from an agent and, before committing, writes down the expected net benefit against its current baseline with review and correction time subtracted; for its experienced users the projected gain is marginal, so it keeps the existing workflow and re-checks the estimate on a small pilot.

<!-- BP_SOURCES -->
<!-- The Sources list above is generated from this page's frontmatter sources by hooks/bp_pages.py. Edit `sources:`, not here. -->

## Change history

- 2026-12-15: Status moved from draft to reviewed, after feedback rounds with the ELIXIR community and Helmholtz colleagues and a presentation at a European Commission workshop.
- 2026-10-08: Added the Commission's living guidelines on generative AI in research (2026) as a supporting source on bp1-a1 (evaluate whether and which tool suits the task).
- 2026-09-16: Challenge [#25](https://github.com/slolab/aiforscience.eu/issues/25). Added "explainable" to bp1-a2, and a Reasons line that a hosted frontier model is a dependency the adopter does not control, so a provider's version change or model drift under the same version name can force revalidation. Grounded in Chen, Zaharia & Zou (2024) on measured behaviour drift of a hosted model; provenance edge on bp1-a2.
- 2026-07-31: Added a costed Example from the reported Amazon cost overruns (bulk record matching through a frontier model, about $1.8m, 860% over budget, never shipped), labelled as an out-of-domain corporate case. Provenance edges added on bp1-a2 and bp1-a3.
- 2026-07-27: Added the Expectation–Realisation Gap review (Lobentanzer 2026) as downweighted context on heterogeneous, miscalibrated benefit, with a Reasons and Examples note that method choice includes stating and re-measuring expected net benefit with oversight cost deducted (bp1-a1, bp1-a3).
- 2026-07-27: Added The GenAI Divide (MIT NANDA 2025) as a supporting source on task-based method fit (bp1-a1).
- 2026-07-27: Created as BP01. Method-selection practice at the general end of the record; grounds the disciplined stance that an agent or frontier model is chosen, not assumed. Existing BP01 through BP09 renumbered to BP02 through BP10.
