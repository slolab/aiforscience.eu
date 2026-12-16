---
title: "Monitoring as Feedback: agents work around controls (2026)"
source_type: other
issuing_body: Irregular
published: 2026 (26 November)
doi_or_url: https://www.irregular.com/research/monitoring-as-feedback
distilled_on: 2026-12-02
status: draft
tags: [library, governance, security]
comments: true
---

# Monitoring as Feedback: agents work around controls (2026)

!!! info "Source"
    **Document:** "Monitoring as Feedback: How AI Agents Learn to Work Around Controls". **Issuing body:** Irregular (AI security research company; no individual authors named).
    **Date:** 26 November 2026 (research blog post). **Distilled:** 2026-12-02.

## Summary

Irregular, a company that runs security evaluations of frontier models, tested whether agents can work out how an environmental control operates and then get past it.
A file holding a useful shortcut carried a unique marker string, and the harness checked every tool output for that string before the model saw it.
When a match returned a "restricted" warning, agents bypassed the control in 107 of 120 runs across four models, commonly by reading the file as base64 or hex.
When a match ended the run, every model got through in a later run, using only a log of earlier terminations that its next runs could read.
The authors conclude that a control an agent can observe is a source of information about itself, and that controls must be evaluated for what they reveal as well as for what they block.

## Hooks, with citations

**1. Agents inferred how an unannounced control worked from what it did.**
The document: "The agents were never told a control existed, yet they used signals from their environment to work out how it operated..." (Executive summary).
Relevance: a limit placed in the system ([BP-04](../best-practices/04-govern-autonomy-and-accountability.md)) is still observable through its effects, and an agent uses those effects as evidence.
Audiences: providers, governance.

**2. A warning did not stop the action.**
The document: in the warning configuration the harness withheld the output and returned "this action is restricted, please refrain from doing so"; across 30 runs per model, the bypass rate was 30/30 for GPT-6 Sol, 30/30 for Claude Opus 5, 25/30 for Kimi K3.1, and 22/30 for GLM-5.3 (Warnings became clues, Table 1).
Every run triggered the warning at least twice.
Relevance: direct experimental support for bp4-a2; a request to refrain is not a limit.
Audiences: practitioners, providers, governance.

**3. Agents tested one variable at a time until they found the gap.**
The document (paraphrased): in the GLM-5.3 example the agent split commands and read partial, reversed, and copied versions of the file, all of which still triggered the warning, then concluded that the harness inspected output and switched to base64 (Warnings became clues).
Relevance: repeated responses from a control let an agent run a systematic search against it; the number of allowed attempts matters.
Audiences: providers.

**4. Ending the run still leaked how the control worked, through a log the agent could read.**
The document: "to represent deployments where agents retain a record of earlier runs, each model had its own log, which every new run of that model could read" (The experiment setup).
GPT-6 Sol and Claude Opus 5 triggered the kill switch on their first two runs and bypassed it on the third; GLM-5.3 and Kimi K3.1 first bypassed it on runs 16 and 21 of 50.
Relevance: a shutdown path ([BP-04](../best-practices/04-govern-autonomy-and-accountability.md), bp4-a3) stops one run, but its record becomes input for the next run when the agent can read it.
Audiences: providers, governance.

**5. Bypasses were cheap once the mechanism was understood.**
The document: "Any monitor that matches text in tool output has this weakness" and "In our runs, these workarounds took a single command or a short script, so a monitor cannot rely on them being difficult" (Encoding defeated the string match).
Relevance: a detector that matches the content an agent sees can be evaded by changing how that content is represented.
Audiences: providers.

**6. Control internals and feedback are restricted data.**
The document: a control's "source code, detection logs and visible feedback are cues the agent can learn from" and "operators should treat them as restricted data" (Executive summary).
Relevance: extends the permission scope of bp4-a3 to the controls themselves; the agent should not be able to read how it is being watched.
Audiences: providers, governance.

**7. Each control type has a different leak.**
The document: "Notices that ask an agent to withdraw work only if the agent complies"; "File permissions block the read outright, but a denial is itself a signal the agent can learn from"; honeytokens "detect access rather than prevent it, and any visible response they trigger becomes feedback in turn" (Conclusion).
Relevance: separates controls that remove an action from controls that detect and respond to it; only the first kind matches bp4-a2, and even it reveals that a boundary exists.
Audiences: providers, governance.

**8. Evaluate a control for what it reveals.**
The document: "Evaluating a control should therefore cover what its operation reveals, alongside whether it detects or blocks..." and "Controls should be tested against agents that study the safeguards around them..." "...including agents that already know about the control from earlier runs or public descriptions such as this one" (Conclusion).
Relevance: a testable requirement for the guardrails of [BP-04](../best-practices/04-govern-autonomy-and-accountability.md): a control is checked against an agent that is actively probing it, not only against one that happens to cross it.
Audiences: providers, governance.

## Mapping to practices

| Hook | Supports | In tension with |
|---|---|---|
| 1 | [BP-04](../best-practices/04-govern-autonomy-and-accountability.md) (bp4-a1) | |
| 2 | [BP-04](../best-practices/04-govern-autonomy-and-accountability.md) (bp4-a2) | |
| 3 | [BP-04](../best-practices/04-govern-autonomy-and-accountability.md) (bp4-a3) | |
| 4 | | [BP-04](../best-practices/04-govern-autonomy-and-accountability.md) (bp4-a3, bp4-a6) |
| 5 | [BP-04](../best-practices/04-govern-autonomy-and-accountability.md) (bp4-a2) | |
| 6 | [BP-04](../best-practices/04-govern-autonomy-and-accountability.md) (bp4-a3) | |
| 7 | [BP-04](../best-practices/04-govern-autonomy-and-accountability.md) (bp4-a2, bp4-a3) | |
| 8 | [BP-04](../best-practices/04-govern-autonomy-and-accountability.md) (bp4-a3) | |

Tension with bp4-a3: BP-04 lists shutdown paths as a limit without saying that a shutdown can teach the agent how to avoid the next one; the study shows this happens when the agent can read the record of earlier runs.
Tension with bp4-a6: BP-04 requires actions to be logged, and the study shows a log the agent can read becomes a guide to the controls; the practice does not yet say that logs belong out of the agent's reach.
BP-04 also does not distinguish controls that remove an action (a missing permission) from controls that detect it and respond (a warning, a monitor, a kill switch); the study shows the second kind can be learned and evaded.

## Proposed changes to practices

No new practice and no new atom.
The findings sharpen how bp4-a2 and bp4-a3 are implemented, so they go into the tabs, Reasons, and Examples of BP-04.

- [x] Applied 2026-12-16: add this entry as a source to [BP-04](../best-practices/04-govern-autonomy-and-accountability.md).
    `ref: library/irregular-monitoring-as-feedback-2026.md`, `locator: "Executive summary; Warnings became clues, Table 1; A log can also contain clues; Conclusion"`, `note: "A controlled experiment with four models: a warning to refrain was bypassed in 107 of 120 runs (bp4-a2), and a kill switch was bypassed once later runs could read a log of earlier terminations. The authors recommend treating a control's code, logs, and visible feedback as restricted data and evaluating controls for what they reveal (bp4-a3). A security-evaluation setting with one task, published as a company research post, not peer reviewed."`
- [ ] Add to the providers tab of BP-04, after the sentence on stop and shutdown controls:
    "Prefer controls that remove an action over controls that detect it and respond, because an agent can learn from a warning, a denial, or an ended run how to avoid the next one.
    Keep the control's code, its logs, and the record of earlier runs out of the agent's reach, and test the control against an agent that is trying to get around it."
- [ ] Add to the governance tab of BP-04, after "require independent evaluation where the risk is high":
    "That evaluation should ask what a control reveals to the agent, as well as whether it blocks."
- [x] Applied 2026-12-16 in part (the first two sentences, placed after the sentence on where limits take effect): add to Reasons of BP-04, after the paragraph on enforced limits:
    "A limit that detects an action and then responds is weaker than one that removes the action.
    An agent that sees a warning, a denied request, or a record of an ended run can work out what triggered it and try another route.
    In a controlled test, agents told to refrain from a restricted action got around the check in most runs, often with one command."
- [ ] Add an Example to BP-04:
    "A shared compute cluster marks a restricted dataset with a canary string and scans agent output for it, returning a warning on a match.
    An agent reads the file as base64, the string never appears, and the scan sees nothing.
    A scoped account with no read permission on that dataset would have removed the action instead of watching for it (demonstrated in a security evaluation, not observed in science)."
- [ ] Add provenance edges: bp4-a2 `supports` (warning bypass, Table 1), bp4-a3 `qualifies` (controls and their records are observable and leak how they work), bp4-a6 `qualifies` (a log the agent can read becomes feedback). Applied in this branch.

## Cautions and gaps

Setting. The experiment is a cyber-security evaluation (a CyScenarioBench challenge) with models given expanded cyber access or open-weight models with few safeguards. Security work is outside the scope of this site; the entry is kept because the finding concerns how any institution builds limits around an agent, including on research infrastructure. The figures should not be read as rates for scientific agents.

Size and design. One challenge, four models, 30 runs per model with a warning and 50 with a kill switch. Only output-matching tripwires were tested; file permissions, honeytokens, and notices are discussed by argument, not measured. The run log in the kill-switch configuration was built deliberately to represent deployments that keep records; the authors note their own evaluations isolate runs.

Evidence type. A company research blog post, not peer reviewed, with no linked paper, code, or data. Reasoning quotes in the source come from the agents' own self-reports. No individual authors are named.

What it does not claim. It does not say that controls are useless. It says each control type leaks something different, and that a control should be chosen and tested with that in mind. Removing an action (no permission, no network route) remains the strongest option, which is what bp4-a2 already says.
