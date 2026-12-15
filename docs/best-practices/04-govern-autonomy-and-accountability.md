---
title: Govern agent autonomy and accountability
nav_title: "Govern agent autonomy and accountability"
practice_id: BP-04
status: reviewed
first_added: 2026-07-25
last_reviewed: 2026-09-16
endorsed_by: []
sources:
  - ref: library/hfd-agentic-ai-hochschulsystem-2026.md
    locator: "§4-6, hooks 3, 5, 6, 7, 9, 10, 11, 12"
    note: '§4 to 6. The "from guidelines to guardrails" framing is quoted at §5.2. That quotation is attributed in the source paper to "Kassorla et al. (2026)", a reference we could not verify as a published work; the underlying point is independently supported by the frameworks below, which is what this practice relies on.'
  - ref: library/ec-expert-forum-2026.md
    locator: "§4.2.3, hooks 1 and 3"
    note: "§4.2.3 (independent audit, evaluation and verification capacity). Consistent with, grounding only."
  - ref: library/ref-nist-ai-rmf.md
    locator: "AI 100-1 GOVERN function; AI 600-1 system inventory and stop-build authority"
    note: "GOVERN roles and accountability (AI 100-1), a documented system inventory, and stop-build authority (Generative AI Profile, AI 600-1)."
  - ref: library/ref-eu-ai-act.md
    locator: "Art. 14 human oversight; Art. 26 deployer duties"
    note: "Articles 14 (human oversight) and 26 (deployer duties) assign oversight to named natural persons."
  - ref: library/ai-omnibus-2026.md
    locator: "Art 5(1a)(a)(ii); Recital 12 (foreseeable-misuse standard)"
    note: "Art 5(1a)(a)(ii). A provider is responsible where a prohibited output is a reasonably foreseeable and reproducible outcome absent adequate technical safeguards, which places the limit in the system rather than in policy (bp4-a1)."
  - ref: library/ref-oecd-ai-principles-2024.md
    locator: "accountability; traceability"
    note: "Traceability placed under Accountability."
  - ref: library/ref-iso-42001-2023.md
    locator: "assigned accountability; AI system inventory; continual improvement"
    note: "Assigned accountability, an AI system inventory, and governance as continual improvement."
  - ref: library/ref-openai-governing-agentic-ai-2023.md
    locator: "constraining the action space; human accountability; action ledger"
    note: "Constraining the action space, human accountability, and an action ledger."
  - ref: library/ref-chan-visibility-2024.md
    locator: "agent identifiers, real-time monitoring, activity logging"
    note: "Agent identifiers, real-time monitoring, and activity logging as the substrate of accountability."
  - ref: library/ref-kolt-governing-agents-2025.md
    locator: "accountability and control of agents"
    note: "Legal treatment of agent accountability and control."
  - ref: library/ref-jrc-ai-in-science-2025.md
    locator: "AI as tool; human accountability in science"
    note: 'AI as a tool with human accountability in science. The HFD source attributes a "situated judgement is not automatable" claim to the JRC; we cite the JRC report for the accountability framing and do not attribute that exact wording to it without a located passage.'
  - ref: library/ref-copilot-word-ai-worm-2026.md
    locator: "Closing thoughts (interpreter analogy; LLMs all the way down)"
    note: "Argues that a model cannot be relied on to judge whether the content it reads is safe, because that content is already shaping the judgement, and that a second model placed in front of it inherits the same exposure; two vendor mitigations, one of them a model upgrade, did not close the class (bp4-a2). A proof of concept in a commercial productivity suite, not an incident observed in science; grounding only."
  - ref: library/era-living-guidelines-genai-2026.md
    locator: "§2 recommendations 1 and 4, pp. 5-6; §5 Agentic AI, p. 12 (fourth version)"
    note: "Using an agent is never a delegation of control or responsibility, and an agent acting for a researcher does not exempt them from legal responsibility (bp4-a5). Non-binding, and addressed to the researcher."
  - ref: library/fda-genai-medical-devices-2026.md
    locator: "§II, p. 3; §V, p. 10; §VI, pp. 19-21 (question 21); §VII.A, p. 22, footnote 24; Appendix A, A.1, p. 26"
    note: "Lists human-oversight checkpoints before irreversible or high-consequence actions as something to test in an agent (bp4-a3), holds that evidence gathered before deployment has to be complemented by monitoring in use (bp4-a4), and asks how monitoring roles can be shared among several parties without diffusing accountability (bp4-a5). Names update notification and audit-log availability as what a model vendor's documentation could carry. A discussion paper on medical devices, with no legal force."
  - ref: library/irregular-monitoring-as-feedback-2026.md
    locator: "Executive summary; Warnings became clues, Table 1; A log can also contain clues; Conclusion"
    note: "A controlled experiment with four models: a warning to refrain was bypassed in 107 of 120 runs (bp4-a2), and a kill switch was bypassed once later runs could read a log of earlier terminations. The authors recommend treating a control's code, logs, and visible feedback as restricted data and evaluating controls for what they reveal (bp4-a3). A security-evaluation setting with one task, published as a company research post, not peer reviewed."
  - ref: library/ref-hex-agent-incident-2026.md
    locator: "Hex, Security incident follow-up (7 December 2026)"
    note: "A security researcher's agent, meant to test a local copy of a package registry, sent 69 exploit requests to the live one (bp4-a3). The registry's operator could account for every request from the command journal and tool-call log on the researcher's server; the agent's conversation, the command output, and a manual shell session were not recorded, and those are the parts it cannot account for (bp4-a6). Security research, not a scientific workflow."
layer: Ecosystem
hitl: n/a
tags: [governance, provider, reviewed]
comments: true
---

<!-- BP_TITLE -->
<!-- The H1 above is generated from this page's frontmatter title by hooks/bp_pages.py. Edit `title:`, not here. -->

## Practice

<div class="afs-practice" markdown>

- An [agent's](../glossary.md#agent) limits ([guardrails](../glossary.md#guardrails)) belong in the system that runs it, not only in written policy.
  { #bp4-a1 }
- An agent cannot be talked into following a rule; it can only be stopped from taking an action.
  { #bp4-a2 }
- Limits have to be implemented in permission scopes, autonomy limits, resource and spend caps, and shutdown paths.
  { #bp4-a3 }
- Regardless of implemented safeguards, something can always go wrong.
  { .afs-practice__pivot #bp4-a4 }
- Thus, every agent also needs a named human owner for each responsibility it carries.
  { #bp4-a5 }
- The agent's actions have to be logged under an attributable identity, so that accountability can be traced after the fact.
  { #bp4-a6 }

</div>

=== "For practitioners"

    When you run an agent in your own work, set its limits where they take effect: what it can access, how far it can act on its own, how much it may consume, and when it must stop and ask.
    Stay the decision-maker for anything that affects results or other people.
    A personal agent connected to your mail and files is part of the institution's risk, even if no one else set it up.
    A group that runs its own server, database, or storage is also its provider.
    Name who owns the machine, separate from whoever runs the agent.
    Before an agent gets write or delete access to shared storage, make sure a backup exists and that the agent's account cannot reach other people's data.

=== "For providers"

    Put the limits you promise in the system, not only in the docs, so an agent cannot exceed its scope by being told to.
    Give operators the stop, escalation, spend-cap, and shutdown controls they need, log agent actions under attributable identities, and record which role holds each responsibility.
    Roll out new agent features in stages, with clear success and go-live criteria.
    Ask model vendors for update notification and audit-log access, and record the model version in the agent inventory.

=== "For governance"

    Written policy alone does not bind a system that acts.
    Move the rules you care about into guardrails and enforced permissions.
    Give each responsibility a named role with clear escalation and shutdown paths, keep a list of the agents in use, require that their actions are logged and attributable, and require independent evaluation where the risk is high.
    A budget an agent can exceed is not a limit; the cap belongs in the system that meters the spending.
    Decide what autonomy the organisation is willing to grant, and treat governance as ongoing, not a one-time policy.

## Reasons

An agent acts.
A policy document tells a person what to do.
It does nothing to a system that only follows the actions it is allowed to take.
As agents get more autonomous, the gap between written rules and enforced limits becomes the main risk.
To close it, put the limits where they take effect: what the agent can access, how far it can act without a human, how much it may consume, and when it must stop or escalate.
A limit that removes an action is stronger than one that detects the action and responds.
An agent that sees a warning, a denied request, or an ended run can work out what triggered it and try another route.
Consumption belongs in that list because an agent that loops does not crash.
It keeps working, and it keeps billing, so an unmetered run can exhaust a budget while staying inside every permission it was granted.
Accountability has to be just as concrete.
If responsibility sits with "the institution" in general, no one is answerable; it has to sit with named roles, with clear paths to escalate and to shut an agent down.
Accountability also needs a record: if an agent's actions are not logged under an attributable identity, no one can reconstruct what it did or hold the right role answerable.
Personal agents with broad access to mail, files, and calendars sit outside all of this, so governance has to cover individual use, not only institutional deployments.
Which external services an agent may send data to is one of its permission scopes; which data may go to which service at all is [BP11](11-decide-where-research-data-may-go.md).
This is the consensus position across the main governance frameworks (NIST, the EU AI Act, OECD, ISO/IEC 42001), which agree on enforced limits, named accountability, an agent inventory, logging, and independent review.

## Examples

- A policy document says the agent must not delete production records, but nothing in the system stops it; a [prompt-injected](../glossary.md#prompt-injection) instruction gets it to do exactly that.
  The rule was written, not enforced.
- The same agent runs with a scoped token that carries no delete permission and a shutdown control a named on-call engineer can trigger, so the injected instruction fails because the action was never available to it.
- An agent with shell access on a shared lab server, running under an account that can see every group's directory, deletes another group's data while cleaning up; there is no backup, and no one owned the machine.
  The same server, with the agent under a scoped account that cannot delete outside its own project, a snapshot taken before write access was granted, and a named owner for the server, would have contained the loss.
- A vendor answers a document-borne injection in a drafting assistant with a detector in front of the model and a model upgrade; the reported payloads stop working, but the class still reproduces at publication, because the assistant still has to read the document in order to judge it.
  Whatever closes the class has to limit what the assistant can do with what it read, since it cannot reliably be told what to ignore (demonstrated in a commercial office suite under coordinated disclosure, not observed in science).
- After an agent writes a wrong value to a shared dataset, the team traces it through the action ledger to the run, the model version, and the role that owned that workflow, and closes the gap.
- Responsibility for an agent sits with "the department" in general; when it misbehaves, no one is answerable and no one has clear authority to shut it down.
- An agent runs against a token ceiling set per run and an alert at half of it; when a misconfiguration sends it looping over the same records, it stops at the ceiling instead of billing for months against a budget that existed only on paper.
- A new agent feature goes live for low-risk cases first, with success and go-live criteria and an accepted risk limit set in advance, before any wider rollout.
- A personal agent connected to a researcher's mail and files is entered in the institution's agent inventory and reviewed like any deployed one, because its broad access is part of the same risk.
- A vendor updates the foundation model under a deployed agent without notice; the institution's evaluation from three months earlier no longer describes the system it is running.
  The contract now requires notice of model updates, and the agent inventory records the model version.

<!-- BP_SOURCES -->
<!-- The Sources list above is generated from this page's frontmatter sources by hooks/bp_pages.py. Edit `sources:`, not here. -->

## Change history

- 2026-12-16: Added the Hex registry incident (2026) as a supporting source on bp4-a3 and bp4-a6: an agent meant to test a local copy ran its exploit against the live service, and the unrecorded parts of the run are the parts the operator cannot account for. Entered in the failures log.
- 2026-12-16: Added the Irregular experiment "Monitoring as Feedback" (2026) as a source on bp4-a2 and bp4-a3, with two sentences in Reasons: a limit that removes an action is stronger than one that detects the action and responds. Atom wording unchanged.
- 2026-12-15: Status moved from draft to reviewed, after feedback rounds with the ELIXIR community and Helmholtz colleagues and a presentation at a European Commission workshop.
- 2026-12-15: Added the Commission's living guidelines on generative AI in research (fourth version, October 2026) as a supporting source on bp4-a5 (using an agent does not delegate control or responsibility).
- 2026-12-15: Added the FDA discussion paper on generative AI-enabled medical devices (2026) as a supporting source on bp4-a3, bp4-a4, and bp4-a5, with an Example (a vendor updates the model under a deployed agent without notice) and one sentence in the providers tab on update notification, audit-log access, and the model version. Atom wording unchanged.
- 2026-10-08: Added a Reasons cross-reference to the new [BP11](11-decide-where-research-data-may-go.md) (where research data may go). The services an agent may send data to stay a permission scope here.
- 2026-09-16: Challenge [#28](https://github.com/slolab/aiforscience.eu/issues/28). Extended the practitioner tab to groups that run their own infrastructure (the group is also the provider; a named owner for the machine; backup and a scoped account before write or delete access to shared storage) and added a shared-lab-server Example. No new atom: the case falls under bp4-a3 and bp4-a5.
- 2026-09-16: Added the Copilot for Word disclosure (Måløy 2026) as a supporting source on bp4-a2, with an Example: a detector model and a model upgrade closed the reported payloads but not the class, because the model has to read the content in order to judge it.
- 2026-07-31: Extended bp4-a3 to name resource and spend caps alongside permission scopes, autonomy limits, and shutdown paths, with matching Reasons, tab, and Example text. An agent inside every permission it was granted can still exhaust a budget, because a looping agent does not crash. Prompted by the reported Amazon cost overruns, recorded in the provenance data as a qualification on bp4-a3.
- 2026-07-27: Added the EU AI Omnibus (2026) as a supporting source on bp4-a1 (technical safeguards in the system, not policy; Art 5(1a) foreseeable-misuse standard).
- 2026-07-27: Renumbered from BP03 to BP04 on inserting the new BP01 (match the method to the task).
- 2026-07-27: Rewrote Examples as concrete scenarios (actor, action, outcome), including anti-patterns, replacing restatements of the practice.
- 2026-07-26: Rewritten to merge action-logging and attributable agent identity into the practice, add independent grounding (NIST, EU AI Act, OECD, ISO/IEC 42001, OpenAI, Chan et al., Kolt), and add two citation caveats: the "guidelines to guardrails / Kassorla et al." attribution in the source could not be verified, and the JRC "not automatable" wording is unconfirmed.
- 2026-07-25: Created from the HFD distillation, grounded in the EU Expert Forum entry.
  New practice added because the guidelines-to-guardrails point is a separate action, not a sub-case of stating a human-in-the-loop level ([BP09](09-human-in-the-loop.md)).
