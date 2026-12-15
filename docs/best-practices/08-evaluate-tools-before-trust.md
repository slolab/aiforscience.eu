---
title: Evaluate / benchmark agentic tools before trusting their outputs
nav_title: "Evaluate tools before trust"
practice_id: BP-08
status: reviewed
first_added: 2026-07-26
last_reviewed: 2026-09-16
endorsed_by: []
sources:
  - ref: library/elixir-tf-agentic-ai-2026.md
    locator: "Cautions and gaps (evaluation of skills/MCP servers as an open question)"
    note: "Cautions and gaps: how to assess whether a skill or MCP server is useful and safe is recorded there as an open question and a candidate future practice."
  - ref: library/ref-reforms-2024.md
    locator: "reporting standards for ML-based science"
    note: "Consensus reporting standards for machine-learning-based science."
  - ref: library/ref-neurips-checklist.md
    locator: "reproducibility and evaluation reporting"
    note: "Reproducibility and evaluation reporting practice."
  - ref: library/mit-genai-divide-2025.md
    locator: "§6.2 p.20 benchmark on operational outcomes, not model benchmarks"
    note: 'Enterprise field evidence that buyers who "benchmark tools on operational outcomes, not model benchmarks" succeed far more often; general benchmark scores do not predict fitness for a specific task (§6.2, pg. 20). Out-of-domain business report; cited as external context.'
  - ref: library/ai-omnibus-2026.md
    locator: "Art 4a; Recital 9 (conditional basis for special-category data in bias detection)"
    note: "Art 4a. The amended AI Act sets a conditional legal basis for processing special-category data to detect and correct bias, an evaluation dimension, subject to strict safeguards (bp8-a2)."
  - ref: library/ref-panickssery-self-preference-2024.md
    locator: "Abstract; self-recognition correlates with self-preference"
    note: "Measured self-preference in LLM evaluators: a model scores its own outputs higher than human annotators do, and the bias grows with its ability to recognise its own text. A judge from the same family as the system under test is not independent evidence (bp8-a6)."
  - ref: library/era-living-guidelines-genai-2026.md
    locator: "§5 Use of AI in peer review, p. 13 (fourth version)"
    note: "Before deploying an AI tool, editors and reviewers assess whether it is the most suitable and reliable means for the specific task (bp8-a2). Non-binding and addressed to peer review; it asks for an assessment, not a benchmark."
  - ref: library/fda-genai-medical-devices-2026.md
    locator: "§V.A, p. 11; §V.B.2, pp. 13-14; §V.C.1, p. 15; §VI.A and §VI.C, pp. 19-21"
    note: "Proposes benchmarking the deployed configuration for a stated task, with acceptance criteria fixed before testing and adjudicators independent of the sponsor and of the model developer, also when the adjudicator is an LLM. Treats benchmarking as insufficient without confirmation in use, and re-benchmarks after any change (bp8-a1, bp8-a3, bp8-a5, bp8-a6, bp8-a7). A discussion paper on medical devices, with no legal force."
  - ref: library/ref-deltascience-2026.md
    locator: "Abstract; §4.1 (Table 5); §5.1"
    note: "On 65 real scientific tasks run five times each, the top agent passed 60.0% of tasks at least once and 49.2% in all five trials, and 68.4% of zero-score runs completed and then failed scientific verification. Supports testing over repeated runs against an independent reference (bp8-a3, bp8-a5). Preprint by the benchmark's builders, not peer reviewed; the tasks are private."
layer: Operational
hitl: n/a
tags: [practitioner, provider, governance, reviewed]
comments: true
---

<!-- BP_TITLE -->
<!-- The H1 above is generated from this page's frontmatter title by hooks/bp_pages.py. Edit `title:`, not here. -->

## Practice

<div class="afs-practice" markdown>

- Run task-specific benchmarks before giving an [agent](../glossary.md#agent) autonomy in your workflow.
  { #bp8-a1 }
- Before an AI system informs scientific work, it needs to prove its suitability for the task at hand.
  { #bp8-a2 }
- For LLM-driven systems, there is no good general proxy (e.g., leaderboards) for their correctness in individual applications.
  { #bp8-a3 }
- Benchmarking is separate from safety ([BP03](03-register-and-vet-interfaces.md)), auditability ([BP07](07-provenance-and-citation.md)), and human oversight ([BP09](09-human-in-the-loop.md)): it asks whether the tool is fit for the task.
  { .afs-practice__pivot #bp8-a4 }
- Benchmarking should be performed before introducing and relying on a solution, and again when the tool or the task changes.
  { #bp8-a7 }
- It is the adopter measuring a tool's performance on representative tasks against an independent reference, and recording how it fails.
  { #bp8-a5 }
- A model is not an independent judge of its own outputs, and a model from the same family shares its failure modes; some human judgement is part of the evidence, in proportion to the stakes.
  { #bp8-a6 }

</div>

=== "For practitioners"

    A tool being available, popular, or well-described is not evidence that it is correct for your task.
    Before you rely on its output, run it on cases where you know the answer, check it across repeated runs, and note where it breaks.
    Do not let a model from the same family grade the results for you; where a model does act as judge, check a sample of its verdicts yourself, against reference answers and criteria fixed before you see the results.
    Keep that evidence; it is what justifies trusting the result.

=== "For providers"

    Publish evaluation evidence for what you ship: how the tool was tested, on what tasks, with what error rate and known failure modes.
    Say who or what judged the outputs, and how much of that judgement was human.
    Make it easy for adopters to reproduce your evaluation.
    Benchmark scores on general tasks do not tell a user whether the tool is reliable for theirs.

=== "For governance"

    Require evaluation before reliance for tools that feed into results or decisions, proportionate to the stakes.
    Fund shared benchmarks and evaluation practice so adopters are not each testing blind.
    Support and fund independent evaluation efforts and community-driven challenges on held-out data.

## Reasons

Whether a tool is safe to connect and whether it is correct are different questions, answered by different people.
Registration and vetting ([BP03](03-register-and-vet-interfaces.md)) concern security at connect time; provenance and auditability ([BP07](07-provenance-and-citation.md)) concern the ability to trace answers after execution.
Evaluation (this practice) concerns accuracy and reliability at use time.
Human oversight ([BP09](09-human-in-the-loop.md)) decides where people check or intervene in a workflow, during or after a run; evaluation decides whether the tool is fit for the task at all, before reliance and again when the tool or the task changes.
Goodhart's law states that a metric that becomes the target ceases to be a good metric; LLM leaderboards today decide on highest-volume investments for frontier AI companies.
Evaluation is the task of users, adopters, and community; only they know the task *and* possess the necessary stakes and incentives to desire an objective evaluation.
The evidence is clear that this cannot be skipped: a single benchmark score does not predict deployment reliability, agents vary run to run, and [confabulation](../glossary.md#confabulation) is common.
A tool that looks capable in a demo can be wrong in ways that only representative testing reveals.
The measuring instrument matters too.
A language model asked to judge outputs favours its own generations; this self-preference has been measured.
Models from the same family share training data and failure modes, so this practice also treats a same-family judge as not independent.
That step is a precaution: the study tested models judging their own outputs, not their relatives'.
The [failures log](failures.md) records an agent granting its own top verification status.
Some human judgement, in proportion to the stakes, belongs in the evidence.
It makes the evaluation independent only when it uses reference answers and criteria fixed before the results are seen.
A person reviewing outputs without either tends to accept plausible output (automation bias, see [BP09](09-human-in-the-loop.md)).

## Examples

- A team adopts a tool because it tops a public leaderboard, then finds it wrong on their own data; the leaderboard measured a different task from theirs.
- Before relying on a tool, the adopter runs it on cases where the answer is known, checks it across repeated runs, and records where it breaks; that evidence is what justifies trusting the result.
- A benchmark runs agents on 65 real scientific tasks, five times per task.
  The best system passes 60.0% of the tasks in at least one run and 49.2% in all five, and 68.4% of the runs that score zero finish and return a result that fails scientific verification.
  An adopter who tests each case once, or who counts a finished run as a pass, overestimates the tool (a preprint, not peer reviewed).
- A tool that looked convincing in a demo is wired into a study without testing, and a confabulated value reaches an analysis before anyone checks it.
- A provider ships evaluation evidence with the tool (tasks, metrics, error rate, known failure modes) that an adopter can reproduce, not only a feature description.
- Red-teaming and hallucination/confabulation testing are run as the safety-and-correctness side of the same evaluation, not a separate afterthought.
- Evaluations follow an established checklist (for example REFORMS for ML-based science, or a reproducibility checklist), so different groups' results are comparable.
- A team scores its literature agent with a judge model from the same vendor family and reports a high pass rate; a sample re-checked by hand shows the judge waved through the same misreadings the agent made, so the score measured agreement, not correctness.
- Regulated instance (medical devices): a 2026 FDA discussion paper proposes testing the system as deployed rather than the foundation model, against acceptance criteria fixed before testing, judged by adjudicators independent of the vendor and of the model developer.
  The system is then confirmed in shadow deployment, where outputs are recorded but not acted on, and the same benchmark is run again after any change to the model, prompts, retrieval, or tools.

<!-- BP_SOURCES -->
<!-- The Sources list above is generated from this page's frontmatter sources by hooks/bp_pages.py. Edit `sources:`, not here. -->

## Change history

- 2026-12-16: Added the DeltaScience benchmark (preprint, 2026) as a supporting source on bp8-a3 and bp8-a5, with an Example: on real scientific tasks the top agent passed 60.0% of tasks at least once in five runs and 49.2% in all five.
- 2026-12-15: Status moved from draft to reviewed, after feedback rounds with the ELIXIR community and Helmholtz colleagues and a presentation at a European Commission workshop.
- 2026-12-15: Added the Commission's living guidelines on generative AI in research (fourth version, October 2026) as a supporting source on bp8-a2 (assess suitability and reliability before deploying a tool in peer review).
- 2026-12-15: Added the FDA discussion paper on generative AI-enabled medical devices (2026) as a supporting source on bp8-a1, bp8-a3, bp8-a5, bp8-a6, and bp8-a7, with an Example labelled as a regulated medical instance. Atom wording unchanged.
- 2026-09-16: Challenge [#32](https://github.com/slolab/aiforscience.eu/issues/32). bp8-a5 now measures against an independent reference; new bp8-a6 says a same-family model judge is not independent and that some human judgement is part of the evidence, in proportion to the stakes, grounded in Panickssery, Bowman & Feng (2024) and the single-witness entry in the failures log. bp8-a4 and Reasons add the boundary with BP09 by purpose, and new bp8-a7 states when to benchmark: BP08 decides whether a tool is fit for the task, before reliance and again when the tool or task changes; BP09 decides where people check or intervene. Reasons separate the measured finding (a model favours its own outputs) from the precaution drawn from it (same-family judges), and say a human check is independent only against reference answers and criteria fixed in advance. Tabs and Examples extended to match.
- 2026-07-27: Added the EU AI Omnibus (2026) as a qualifying source on bp8-a2 (conditional legal basis for special-category data in bias detection; Art 4a).
- 2026-07-27: Added The GenAI Divide (MIT NANDA 2025) as a supporting source on outcome-based evaluation over benchmark scores (bp8-a3).
- 2026-07-27: Renumbered from BP07 to BP08 on inserting the new BP01 (match the method to the task).
- 2026-07-27: Rewrote Examples as concrete scenarios (actor, action, outcome), including anti-patterns; kept the labelled instance (REFORMS).
- 2026-07-26: Created.
  New practice for adopter-side evaluation of agentic tools, distinct from vetting at registration ([BP03](03-register-and-vet-interfaces.md)) and from self-audit of one's own agent ([BP04](04-govern-autonomy-and-accountability.md)).
  The ELIXIR task force flagged evaluation as an unresolved open question; red-teaming and hallucination-rate testing fold in as its safety and correctness dimensions.
