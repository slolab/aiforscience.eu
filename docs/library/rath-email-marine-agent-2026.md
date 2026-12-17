---
title: "An Email-Based Marine Data-Science Agent (2026)"
source_type: preprint
issuing_body: "Rath, Buck, Loser & Schoening (GEOMAR Helmholtz Centre for Ocean Research Kiel)"
published: 2026 (16 December)
doi_or_url: https://doi.org/10.48550/arXiv.2612.26727
distilled_on: 2026-12-17
status: draft
tags: [library, infrastructure, governance, security]
comments: true
---

# An Email-Based Marine Data-Science Agent (2026)

!!! info "Source"
    **Document:** Rath, W., Buck, V., Loser, J. F., and Schoening, T. "An Email-Based Marine Data-Science Agent", arXiv:2612.26727, version 1 (52 pages; code at [doi.org/10.5281/zenodo.25293495](https://doi.org/10.5281/zenodo.25293495)). **Issuing body:** the authors, GEOMAR Helmholtz Centre for Ocean Research Kiel.
    **Date:** 16 December 2026 (preprint, not peer reviewed). **Distilled:** 2026-12-17.

## Summary

Four authors at a marine research centre report a seven-week pilot of a data-science agent that researchers used by plain email.
The agent finds public data, writes and runs code in a sandbox container per conversation, and returns files, a reproducibility pack with the code and data sources, and after larger analyses a PDF report checked by a second agent.
Eighteen selected and briefed users, the developers among them, sent 144 requests in 65 sessions; the system answered 143, with a median time to answer of 13 minutes and about 205 USD of LLM cost in total.
The paper documents which controls are enforced in code and which are only instructions to the model, lists the risks it accepts for a pilot on public data, and reproduces the prompts.
The authors did not assess how often the results were correct, and they state that production use needs more independent checks.

## Hooks, with citations

**1. The paper separates what is instructed from what is enforced, and puts the consequential steps in code.**
The document: "The agentic part of the workflow is set by the agent instructions (Appendix B.3) and is not enforced in code."
The checks on incoming and outgoing email, the sandbox isolation, and the sending of email are enforced in code, "because instructions to an LLM give no guarantee to follow the desired procedure" (§3.4, p. 8).
For incoming email, code enforces that the check runs and that its result decides whether the agent acts; "the verdict on the content of a request comes from an LLM" (Figure 2, p. 7).
"Email is sent only by the email plugin of the agent harness, and the agent has no access to the service mailbox" (§3.8, p. 10); LLM keys are never in the sandbox, and each conversation has its own container with no route to the host or the internal network (§3.7, p. 9).
Relevance: a working scientific service built on the distinction in [BP-04](../best-practices/04-govern-autonomy-and-accountability.md) (bp4-a1, bp4-a2), with the permission scopes of bp4-a3 listed control by control.
Audiences: providers, governance.

**2. A control in which a model judges is not a boundary.**
The document: "Controls in which an LLM judges, namely the gate and the command approval, lower the rate of misuse but are no security boundary and give no guarantee against prompt injection" (§4.2, p. 15).
The gate is the LLM that screens each incoming email; the command approval is a smaller LLM that allows or refuses commands flagged as risky.
"Because the gate shares the LLM of the agent (Sections 3.5 and 5.5), it also shares its blind spots, and a text that defeats one is more likely to defeat the other" (§3.3, p. 7).
Relevance: supports bp4-a2; the authors rank each remaining risk as high when "only the behaviour of the agent LLM stands in the way" (§4.2, p. 15).
Audiences: providers, governance.

**3. The screening model blocked legitimate requests and no harmful ones.**
The document: "Screening the seven emails that the gate rejected during the pilot (Section 5.5) found all seven rejections wrong" (§6.2, p. 22).
In five of the seven, the gate read a request to upload a result or return it by email as a forbidden request to contact third parties (§6.2, p. 22-23).
The gate ran 163 checks in the pilot (§5.5, p. 21).
Relevance: a screening step in front of an agent has a cost in refused legitimate work, and that cost is measurable; the authors report that tuning it "took, and still takes, considerable effort" (§6.2, p. 22).
Audiences: providers.

**4. The pilot accepts the injection risk that comes with open internet access, and says under which conditions that stops being acceptable.**
The document: inside the sandbox the agent holds the user's data, reads untrusted content, and can send data out, and the authors rank indirect prompt injection as a high remaining risk (§4.1, p. 13; Table 3, p. 16).
"The pilot limited the private data by policy, not by technique" (§4.1, p. 13).
"Outside these pilot conditions, with sensitive data or an open group of users, it would be important to eliminate at least one of the three conditions of the lethal trifecta" (§4.3, p. 15).
Relevance: a worked instance of the trade-off in [BP-03](../best-practices/03-register-and-vet-interfaces.md) (bp3-a7); for [BP-11](../best-practices/11-decide-where-research-data-may-go.md) (bp11-a5) it shows a deployment that relied on instructions to users, and limits that choice to public data and briefed users.
Audiences: providers, governance.

**5. Everything the agent reads is treated as disclosed to the model provider.**
The document: "We consider everything sent to an LLM provider as disclosed to untrusted third parties" (§4.1, p. 15).
All email text, attachments, and results go to the external provider; the institutional account requests zero data retention, and participants "were explicitly asked to treat everything they send as public" (§4.4, p. 15-17).
For a rollout, "case-by-case decisions and protection levels for data would be needed, which may lead to different LLM providers for requests of different sensitivity" (§6.3, p. 23).
Relevance: supports bp11-a4 and bp11-a2, and names the routing of requests by data sensitivity as the step a wider deployment needs (bp11-a3).
Audiences: practitioners, providers, governance.

**6. Skills are curated and reviewed by people; the agent writes none and keeps no memory.**
The document: the skills "are reviewed and maintained by team members, most of whom are experts in marine data science" (§3.6, p. 9).
The harness's automatic skill accumulation is switched off because "we found the accumulated skills to lack the rigour and accuracy needed for a service trusted with scientific work", and because "automatically generated shared skills could carry maliciously planted text into the sessions of other users" (§3.6, p. 9).
A future version "needs a way for users to propose skills or corrections to skills, for instance through merge requests to a git repository like the one in which the team already reviews skills" (§6.3, p. 23).
Relevance: supports [BP-03](../best-practices/03-register-and-vet-interfaces.md) (bp3-a2, bp3-a3): a skill is an instruction channel into every user's session, so it passes human review before the agent can load it.
Audiences: providers.

**7. A review agent on the same model passed an error that the requester found.**
The document: "While the review agent starts with a fresh context, it still uses the same LLM as the main agent. Hence, it is only independent in terms of context and may share the biases and blind spots of the LLM" (§3.4, p. 8).
In one session, "only the user, who is the first author, spotted an error in a figure that both the main agent and the review agent had missed"; a subagent told to refute the figure then confirmed the cause (§6.1, p. 22; Appendix A.4, p. 40).
"A review agent on an LLM of another provider would help only in part (Section 3.4), because errors have been found to be correlated across providers as well" (§6.1, p. 22).
Relevance: a case from scientific data analysis for bp8-a6 in [BP-08](../best-practices/08-evaluate-tools-before-trust.md); the answer that carried the error told the user "Independent AI review verified the calculations and signs" (Appendix A.4, p. 40).
Audiences: practitioners, providers.

**8. Correctness was not measured, and the authors withhold production use on that ground.**
The document: "we did not systematically assess how often results were wrong, or how often users noticed" (§6.1, p. 22).
The review agent "found errors, caught invented citations, and intervened where it perceived an over-interpretation of the results, but we have not counted these cases" (§6.1, p. 22).
"For production use, more independent checks of the results produced by the agent are needed" (§7, p. 24).
Relevance: consistent with bp8-a2; the pilot users were told "not to rely on the availability and trustworthiness of the system for production research" (§5.1, p. 17), so the missing evaluation is stated, and reliance is held back until it exists.
Audiences: practitioners, governance.

**9. Every answer with files carries the code, the data sources, and a record of the process.**
The document: the agent is instructed to include "a repro pack, a zip file with all scripts, the data sources, a record of the process, the review notes if a review ran, and the versions of the software used" (§3.8, p. 10).
The instructions require a persistent identifier per source ("the CMEMS dataset ID and version, the PANGAEA DOI with its citation, or the server URL and stream IDs") and restrict reported numbers to those "that your code printed in this conversation" (Appendix B.3, p. 45).
A report states "that a data science AI agent made it and that no human reviewed it (unless one did; never claim a review that did not happen)" (Appendix B.3, p. 47).
Limits: "The repro pack lists software versions but currently has no lock file or container. Hence, we expect limited long-term reproducibility" (§3.8, p. 10), and "How to make the agentic parts of the workflow reproducible remains an open question" (§6.2, p. 23).
Relevance: an implemented form of all three atoms of [BP-07](../best-practices/07-provenance-and-citation.md); these are instructions to the model, not enforced in code (hook 1).
Audiences: practitioners, providers.

**10. A slow medium moves decisions from the user to the agent, and moves command approval from the user to a model.**
The document: the balance between asking and deciding "differs from chat-based interaction, where a question costs seconds, whereas by email it may cost hours" (§3.4, p. 7).
"Users cannot see which steps the agent takes and which tools it calls, and they cannot monitor and influence its behaviour as closely" (§3.2, p. 6).
"Users are never asked to approve commands, because a question by email could easily take hours to answer" (§3.7, p. 9).
The agent is told to ask a clarifying question "about once per conversation, not as a habit", and otherwise to use a default "and say in the reply what you assumed" (Appendix B.3, p. 48).
Relevance: for [BP-09](../best-practices/09-human-in-the-loop.md), the human role is a final check on the delivered result, stated as such; the in-process approval a chat tool would give the user is replaced by a model that the authors do not count as a boundary (hook 2).
Audiences: practitioners, providers.

**11. Cost is shown per answer; spend was not capped, and a day without credit went unnoticed.**
The document: "To enable users to judge the quality of the service in the context of its cost (Kapoor et al., 2025), the email plugin adds a footer to each answer" with the models, effort levels, tokens, and cost (§3.8, p. 10).
On shared credit: "A request or planted text can keep the agent busy and use up the credit, which stops the service for all users until the credit is topped up (medium)" (Table 3, p. 16).
"The out-of-credit day (Section 5.4) shows that monitoring must cover the LLM account, because the canary service and the liveness check (Section 3.9) bypass the LLM and stayed green even though the agent was not functional" (§6.1, p. 22).
A session cost a median of 1.7 USD and at most 23 USD (§5.5, p. 20).
Relevance: bears on the resource and spend caps of bp4-a3; the system had rate limits on outgoing email and resource limits per sandbox, and the paper lists no limit on LLM spend per user or session.
Audiences: providers, governance.

**12. The human-facing interface was chosen for zero setup, after a chat interface failed its own developers.**
The document: "Getting started with the chat was hard even for the development team (Section 6.1), so we moved to email within days" (§5.1, p. 17).
"We saw no technical problem when onboarding users to the email interface" (§6.1, p. 21).
Developing the system "took the equivalent of more than one person-month of full-time work. At any plausible daily rate, this far exceeds the cost of all LLM use during the pilot" (§5.5, p. 21).
Relevance: for a shared agent service, onboarding effort and engineering time were the larger costs, not model use; no practice covers the choice of the human-facing channel.
Audiences: providers, governance.

## Mapping to practices

| Hook | Supports | In tension with |
|---|---|---|
| 1 | [BP-04](../best-practices/04-govern-autonomy-and-accountability.md) (bp4-a1, bp4-a2, bp4-a3) | |
| 2 | [BP-04](../best-practices/04-govern-autonomy-and-accountability.md) (bp4-a2) | |
| 3 | | |
| 4 | [BP-03](../best-practices/03-register-and-vet-interfaces.md) (bp3-a7) | [BP-11](../best-practices/11-decide-where-research-data-may-go.md) (bp11-a5) |
| 5 | [BP-11](../best-practices/11-decide-where-research-data-may-go.md) (bp11-a2, bp11-a4) | |
| 6 | [BP-03](../best-practices/03-register-and-vet-interfaces.md) (bp3-a2, bp3-a3) | |
| 7 | [BP-08](../best-practices/08-evaluate-tools-before-trust.md) (bp8-a6), [BP-09](../best-practices/09-human-in-the-loop.md) (bp9-a5) | |
| 8 | [BP-08](../best-practices/08-evaluate-tools-before-trust.md) (bp8-a2) | |
| 9 | [BP-07](../best-practices/07-provenance-and-citation.md) (bp7-a1, bp7-a2, bp7-a3) | |
| 10 | [BP-09](../best-practices/09-human-in-the-loop.md) (bp9-a2) | [BP-09](../best-practices/09-human-in-the-loop.md) (bp9-a5) |
| 11 | [BP-04](../best-practices/04-govern-autonomy-and-accountability.md) (bp4-a3) | |
| 12 | | |

Tension with bp11-a5: the pilot kept sensitive data out by asking users not to send it, where bp11-a5 says instructions alone are insufficient; the authors accept this only for public data and briefed users and name technical limits as a condition for anything wider.
Tension with bp9-a5: a human check that takes hours by email was replaced by a model approving commands, and the remaining human check, reading the delivered result, depends on the reader's expertise; in the one documented case an expert user caught what the model review passed.
Hook 3 has no mapping: no practice states that a screening step is also measured for the legitimate work it refuses.
Hook 12 has no mapping: [BP-06](../best-practices/06-design-around-user-tasks.md) covers the interface between an agent and its tools, not the channel through which a person reaches the agent.

## Proposed changes to practices

No new practice and no new atom.
The paper is a deployment report from one research centre, so its yield is grounding and Examples.

- [ ] Add this entry as a source to [BP-08](../best-practices/08-evaluate-tools-before-trust.md).
    `ref: library/rath-email-marine-agent-2026.md`, `locator: "§3.4, p. 8; §6.1, p. 22; Appendix A.4, p. 40; §7, p. 24"`, `note: "A pilot of a data-analysis agent at a research centre. A review agent on the same model as the main agent passed a figure with an error, and the requesting scientist found it (bp8-a6). The authors did not measure how often results were wrong and state that production use needs more independent checks (bp8-a2). A preprint by the system's builders; one documented case, not a rate."`
- [ ] Add an Example to BP-08:
    "A research centre's data-analysis agent hands every report to a second agent for review before sending it.
    The reviewer starts with a fresh context and runs on the same model.
    In one analysis of ocean-current data, the reviewer confirmed the calculations and signs of a figure, and the requesting scientist then saw from the plot that a gradient had been computed on interpolated values.
    The operators record the reviewer as independent in context only."
- [ ] Add this entry as a source to [BP-04](../best-practices/04-govern-autonomy-and-accountability.md).
    `ref: library/rath-email-marine-agent-2026.md`, `locator: "Figure 2, p. 7; §3.4, p. 8; §3.7 to 3.8, p. 9-10; §4.2, p. 15; Table 3, p. 16; §5.4, p. 20; §6.1, p. 22"`, `note: "A deployed research service that states which controls are code and which are instructions: sending results and sandbox isolation are enforced in code, and so is the rule that every email is checked before the agent acts on it. The check on an incoming request is itself a model's verdict, and the authors do not count a control in which a model judges as a boundary (bp4-a1, bp4-a2). The agent has no access to the mailbox or the model keys (bp4-a3). The paper lists no cap on LLM spend per user, and a day without credit went unnoticed because the health checks did not call the model. A preprint by the system's builders."`
- [ ] Add to the providers tab of BP-04, one sentence:
    "Include the model account in health monitoring: a check that does not call the model stays green when the credit has run out."
- [ ] Add this entry as a source to [BP-09](../best-practices/09-human-in-the-loop.md).
    `ref: library/rath-email-marine-agent-2026.md`, `locator: "§3.2, p. 6; §3.4, p. 7; §3.7, p. 9; Appendix B.3, p. 48"`, `note: "An agent used by email, where a question to the user can take hours. The operators moved command approval from the user to a model and told the agent to decide more on its own and state its assumptions, which leaves the user a final check on the delivered result (bp9-a2, bp9-a5). A preprint; 18 selected users."`
- [ ] Add an Example to BP-09:
    "An agent that researchers reach by email cannot ask for approval mid-run without waiting hours for the reply.
    Its operators state the level as a final check: the agent decides on its own, lists the assumptions it made in the answer, and the requester reviews the result and the attached code."
- [ ] Add this entry as a source to [BP-07](../best-practices/07-provenance-and-citation.md).
    `ref: library/rath-email-marine-agent-2026.md`, `locator: "§3.8, p. 10; Table 2, p. 11; Appendix B.3, p. 45-47"`, `note: "Each answer with files carries a reproducibility pack: the scripts, one provenance block per data source with its identifier, citation, licence, and access date, a process record with the request, models, and decisions, and the review notes (bp7-a1, bp7-a3). Reports state that an AI agent made them and whether a human reviewed them (bp7-a2). The authors expect limited long-term reproducibility because the pack lists software versions without a lock file or container."`
- [ ] Add this entry as a source to [BP-11](../best-practices/11-decide-where-research-data-may-go.md).
    `ref: library/rath-email-marine-agent-2026.md`, `locator: "§4.1, p. 13-15; §4.3 to 4.4, p. 15-17; §6.3, p. 23"`, `note: "The operators treat everything sent to the model provider as disclosed (bp11-a4) and use an institutional account with zero data retention (bp11-a2). The pilot kept sensitive data out by instruction to its users; the authors accept that for public data and briefed users only, and name technical limits and protection levels for data as conditions for wider use (bp11-a5)."`
- [ ] Provenance edges for bp3-a2, bp3-a3, bp3-a7, bp4-a1, bp4-a2, bp4-a3, bp7-a1, bp7-a2, bp7-a3, bp8-a2, bp8-a6, bp9-a2, bp9-a5, bp11-a2, bp11-a4, and bp11-a5. Applied in this branch.
- [ ] Editors to consider, no text proposed: whether a screening step in front of an agent should be measured for the legitimate requests it refuses (hook 3).
    One source is not enough for an atom.

## Cautions and gaps

Evidence type. A preprint, version 1, not peer reviewed, written by the team that built and operates the system.
The authors disclose that a coding agent wrote most of the system code and that agents drafted text for the manuscript, which the authors rewrote or checked.

Size and selection. Eighteen users, selected, briefed, and including the developers; two of the four reproduced sessions come from the first author.
No survey was run.
The figures on time, cost, and use describe this group and should not be read as rates for a wider user base.

Correctness. The paper reports use and setup, not result quality.
The review-agent miss (hook 7) is one documented case; the paper gives no count of errors caught or missed.

Load and security. The system was never fully loaded.
No security incident became known during the pilot; after it, the team closed a gap through which an allowed sender could have received another user's file, and found no case of it in the monitoring records (§4.2, p. 15).
The gate's test set is synthetic (78 emails).

Domain and data. One field (marine science) and mostly public data.
The risk acceptance in hook 4 rests on that; it does not transfer to personal, confidential, or controlled-access data.

Out of scope for the practices. Email authentication, container hardening, browser isolation of agent-written pages, and hosting choices are engineering detail and are not distilled.
Model and harness names are as reported and will date quickly.

Framing to avoid. The paper does not show that email is a better interface than chat in general; it reports that one chat system was hard to set up and that email needed no setup.
