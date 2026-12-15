---
title: State human-in-the-loop requirements explicitly
nav_title: "State human-in-the-loop requirements"
practice_id: BP-09
status: reviewed
first_added: 2026-07-25
last_reviewed: 2026-09-16
endorsed_by: []
sources:
  - ref: library/elixir-tf-agentic-ai-2026.md
    locator: "Best Practice, item 7"
    note: "Best Practice item 7."
  - ref: library/hfd-agentic-ai-hochschulsystem-2026.md
    locator: "§4.1 and §6, hooks 3 and 11"
    note: "§4.1 (explicit intervention points) and §6 (defined escalation and control). Consistent with, grounding only."
  - ref: library/ref-eu-ai-act.md
    locator: "oversight must be effective; automation bias named"
    note: "Article 14 requires oversight to be effective, and names automation bias as a hazard the overseer must be able to counter."
  - ref: library/ref-nist-ai-rmf.md
    locator: "AI 600-1: oversight calibrated to risk"
    note: "The Generative AI Profile (AI 600-1) sets oversight calibrated to the risk level."
  - ref: library/ref-elish-2019.md
    locator: "the nominal human absorbs blame for uncontrollable systems"
    note: "Shows the nominal human in the loop can absorb blame for a system they cannot realistically control."
  - ref: library/ref-green-2022.md
    locator: "human-oversight mandates often fail to deliver"
    note: "Finds that mandates for human oversight of algorithms often fail to deliver the protections claimed for them, so a stated level has to be designed for effectiveness."
  - ref: library/ref-copilot-word-ai-worm-2026.md
    locator: "Stage 1; Disclosure status at publication"
    note: "Human review of the attached and the generated document was the only mitigation offered to customers, and both the payload (white 8-point text) and the edits it caused were too subtle for an attentive reviewer to catch until the model was made to announce its own edits, so a check that does not show what the model read and changed fails in deployment (bp9-a5). A proof of concept in a commercial productivity suite, not an incident observed in science; grounding only."
  - ref: library/ref-cnil-cianum-agentic-ai-2026.md
    locator: "p. 14"
    note: "Human intervention required for actions whose consequences are judged critical, with the user choosing which actions need it (bp9-a1). Exploratory, non-binding."
  - ref: library/era-living-guidelines-genai-2026.md
    locator: "§2 recommendations 1 and 6, pp. 5, 7; §5 peer review, p. 13; footnote 29, p. 17 (fourth version)"
    note: "Researchers set checkpoints so an agent's critical decisions are validated by them; evaluators and reviewers do not delegate the judgement of scientific merit; footnote 29 separates human-in-the-loop, human-on-the-loop, and human-in-command, and says intervention in every decision cycle is often neither possible nor desirable (bp9-a1, bp9-a2). Non-binding."
  - ref: library/fda-genai-medical-devices-2026.md
    locator: "§IV, pp. 6-7; §V.D.1, p. 16; Appendix A, E.4, p. 25"
    note: "Distinguishes a function under continuous professional supervision from a fully autonomous one (bp9-a2). Holds that a disclaimer does not make an output less directive, and proposes evaluating the person and the system together as they will work (bp9-a5). A discussion paper on medical devices, with no legal force."
layer: Operational
hitl: in-process
tags: [practitioner, provider, governance, reviewed]
comments: true
---

<!-- BP_TITLE -->
<!-- The H1 above is generated from this page's frontmatter title by hooks/bp_pages.py. Edit `title:`, not here. -->

## Practice

<div class="afs-practice" markdown>

- Every [agent](../glossary.md#agent) use case should state its [human-in-the-loop](../glossary.md#hitl) (HITL) level plainly.
  { #bp9-a1 }
- HITL involvement can be mandatory or optional; it can range between tight in-process control and a mere final check.
  { #bp9-a2 }
- A workflow stating no HITL involvement means it has full autonomy.
  { #bp9-a3 }
- Left unstated, no one knows where a person is required and where the agent acts alone.
  { #bp9-a4 }
- Stating the level is necessary, but not sufficient: the check has to be designed so it actually works in deployment.
  { .afs-practice__pivot #bp9-a5 }
- HITL engagement provenance should be recorded according to [BP07](07-provenance-and-citation.md).
  { #bp9-a6 }

</div>

=== "For practitioners"

    Know the HITL level of the agent workflows you use, and do not assume a check that has not been stated.
    For anything that changes results or affects others, keep a real human decision point even if the tool lets you skip it.
    Do not automate approval; acceptance without scrutiny is not oversight.

=== "For providers"

    State the HITL level for each use case you support, and build the check into the workflow; do not count on the user to remember or even know.
    Match the check to the stakes, have the system enforce the stated level, and design the check so the human can actually understand and override the output.
    Try to facilitate understanding and to prevent "just clicking approve."

=== "For governance"

    Stated HITL levels make oversight auditable.
    Require each use case to declare its level and enforce it.
    Make stronger checks mandatory where actions have real consequences.
    Test that the oversight works in practice rather than assuming a named reviewer is enough.
    This includes peer-review integrity: confidential manuscripts should not be uploaded to external models, and reviewer AI use should be declared.
    The same holds for funders' evaluation of proposals.

## Reasons

How much oversight is right depends on the use case.
A low-stakes lookup and an action that changes a record or a result do not need the same check.
If the level is unstated, oversight is left to chance, which is neither reliable nor checkable.
But a stated level is not a guarantee.
There is strong evidence that human oversight often fails in practice: people defer to plausible-looking output (automation bias), rubber-stamp at scale, and can be left holding blame for systems they could not realistically control (for instance, due to volume).
So the check must be designed for effectiveness, giving the human what they need to understand and override.
Pipelines need to be assessed for realistically achievable volumes.
The four labels used here (mandatory / optional, in-process / final check) are a useful shorthand, not settled standards.
Agent autonomy is a spectrum from tight supervision to full autonomy.
Stating and enforcing HITL levels fulfils part of [BP04](04-govern-autonomy-and-accountability.md) at the single use case level.
The HITL level decides where people check or intervene in a workflow, during or after a run; whether the tool is fit for the task at all is settled by evaluation ([BP08](08-evaluate-tools-before-trust.md)), before reliance and again when the tool or the task changes.

## Examples

- A workflow never states its HITL level; each user assumes someone else checks, and an unreviewed agent edit reaches a shared record.
- Every use case instead declares its level from a short list (mandatory, optional, in-process, final check), and a workflow that declares none is understood to run at full autonomy, so the choice is explicit.
- A pipeline has a mandatory "human approves each item" step, but at hundreds of items an hour the reviewer clicks approve without reading; the check exists on paper and fails in practice.
- The check is designed so the human can actually judge: it shows what changed, at a realistic volume, with approve, edit, veto, and stop, and the strength of the check is set by the stakes.
- A drafting assistant's only safeguard is that a person reviews the attached documents and the generated one.
  The hidden instructions in one attachment are white 8-point text and the figures the assistant halved look plausible, so an attentive reviewer misses both; the manipulation surfaces only once the assistant is told to announce its own edits.
  A review step that shows a clean-looking document, without what the model read and what it changed, is a check that exists on paper.
  That record of what the model read and changed is the provenance [BP07](07-provenance-and-citation.md) asks for (demonstrated in a commercial office suite under coordinated disclosure, not observed in science).
- The stated level is enforced by the system rather than left to habit, which ties it to the guardrails in [BP04](04-govern-autonomy-and-accountability.md), and the HITL engagement is recorded in provenance ([BP07](07-provenance-and-citation.md)) so oversight is auditable instead of assumed.
- A reviewer uploads a confidential manuscript to an external model against the stated boundary of the conference for a high-stakes task. They submit the AI-generated review without declaring the AI use. The conference had inserted a [prompt injection](../glossary.md#prompt-injection) into their review version and catches the reviewer with the prompted output form. The reviewer is barred from conference participation for two years.
- Clinical instance: a patient-facing assistant appends "talk to your doctor" to a dosing instruction.
  A 2026 FDA discussion paper takes the view that the disclaimer does not make the output less directive, so the oversight has to sit with a person who can judge the output.
- A team evaluates its check as it will run, person and agent together on real cases, instead of scoring the agent alone.

<!-- BP_SOURCES -->
<!-- The Sources list above is generated from this page's frontmatter sources by hooks/bp_pages.py. Edit `sources:`, not here. -->

## Change history

- 2026-12-15: Status moved from draft to reviewed, after feedback rounds with the ELIXIR community and Helmholtz colleagues and a presentation at a European Commission workshop.
- 2026-12-15: Added the Commission's living guidelines on generative AI in research (fourth version, October 2026) as a supporting source on bp9-a1 and bp9-a2 (checkpoints for an agent's critical decisions; levels of oversight). The governance tab extends the peer-review line to funders' evaluation of proposals.
- 2026-12-15: Added the FDA discussion paper on generative AI-enabled medical devices (2026) as a supporting source on bp9-a2 and bp9-a5, with two Examples: a disclaimer does not replace a person who can judge the output (labelled as a clinical instance), and the check is evaluated with person and agent together. Atom wording unchanged.
- 2026-10-08: Added the CNIL and CIANum note on agentic AI (2026) as a supporting source on bp9-a1 (human validation for critical actions).
- 2026-09-16: Challenge [#32](https://github.com/slolab/aiforscience.eu/issues/32). Reasons state the boundary with BP08 by purpose: the HITL level decides where people check or intervene, during or after a run; whether the tool is fit for the task is settled by evaluation, before reliance and again when the tool or task changes.
- 2026-09-16: Added the Copilot for Word disclosure (Måløy 2026) as a supporting source on bp9-a5, with an Example: human review that does not show what the model read and changed missed both the hidden payload and the edits it caused.
- 2026-07-27: Renumbered from BP08 to BP09 on inserting the new BP01 (match the method to the task).
- 2026-07-27: Rewrote Examples as concrete scenarios (actor, action, outcome), including anti-patterns (unstated level, rubber-stamping at volume), replacing restatements of the practice.
- 2026-07-26: Renumbered from BP08 to BP09 in the reordering.
  Added grounding (EU AI Act Article 14, NIST AI 600-1) and a caveat that a stated level is necessary but not sufficient (automation bias, rubber-stamping, moral crumple zones; Elish 2019, Green 2022), plus a peer-review confidentiality instance.
- 2026-07-25: Created from the ELIXIR TF distillation (hook 8), grounded in the HFD paper.
