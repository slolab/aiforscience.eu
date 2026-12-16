---
title: "DeltaScience: benchmarking AI agents on real scientific problems (2026)"
ref_id: deltascience-2026
source_type: paper
issuing_body: "Xu et al. (DeltaScience Team), arXiv preprint"
published: 2026
doi_or_url: https://doi.org/10.48550/arXiv.2611.35868
added_on: 2026-12-15
grounds: [BP-08]
tags: [library, reference]
comments: true
---

# DeltaScience: benchmarking AI agents on real scientific problems (2026)

!!! info "Reference"
    **Citation:** Xu, M., Shen, X., Ou, S., et al. (DeltaScience Team). "DeltaScience: Benchmarking AI Agents on Real Scientific Problems", arXiv:2611.35868, version 3 (9 December 2026; version 1, 26 November 2026). **Type:** preprint (technical report, not peer reviewed). **Link:** [doi.org/10.48550/arXiv.2611.35868](https://doi.org/10.48550/arXiv.2611.35868).

## What it is

A benchmark of 65 private real-world scientific tasks in seven discipline groups (chemistry, physics, life sciences, mathematics and computer science, materials science, engineering, earth science).
Eleven combinations of model and agent harness each ran five independent trials per task, 3,575 runs in total.
An independent automated verifier scores each run on scientific metrics specific to the task.
The top combination scored 61.3 (95% confidence interval 51.3 to 70.6).
It passed 60.0% of the tasks in at least one of five trials and 49.2% in all five.
Across all combinations, 61.1% of task and combination pairs never passed in five trials.
Of the runs that scored zero, 68.4% completed execution and failed scientific verification; 28.2% ran out of budget and 3.4% were refusals or harness errors.
The authors conclude that "single-trial benchmarks systematically overstate real-world scientific reliability."
A technical report by the benchmark's builders, not peer reviewed; the tasks are private, so a reader cannot inspect them.

## Role in the practices

- Grounds [BP08](../best-practices/08-evaluate-tools-before-trust.md): on scientific tasks, a result from one trial overstates how often an agent succeeds, so a single score is a poor proxy for correctness in an individual application (bp8-a3).
  Two thirds of the zero-score runs finished and returned a result that failed verification, so a run that completes is not evidence of a correct result, and the failures only show against an independent reference (bp8-a5).

Atom-level for/against detail and quotes are in the provenance data (`assets/provenance.yml`), keyed by practice atom.
