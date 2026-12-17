---
title: "AI in Science: Early Insights, v2 (2026)"
ref_id: google-ai-in-science-2026
source_type: working paper
issuing_body: Authors at Google, Google DeepMind, and MIT FutureTech
published: 2026 (December)
doi_or_url: https://ai.google/static/documents/AIinScience2.0.pdf
distilled_on: 2026-12-17
status: draft
tags: [library, adoption]
comments: true
---

# AI in Science: Early Insights, v2 (2026)

!!! info "Source"
    **Document:** "AI in Science: Early Insights" (second version, 67 pages).
    **Authors:** Mihai Codreanu, Alex Imas, Juan Mateos-Garcia, and 18 co-authors at Google, Google DeepMind, and MIT FutureTech.
    **Date:** December 2026 (PDF dated 14 December 2026). **Distilled:** 2026-12-17.
    The authors state that the views are their own and not the official positions of Google, Google DeepMind, or MIT.

## Summary

A working paper by authors at Google, Google DeepMind, and MIT FutureTech that describes how scientists use AI.
Its usage evidence comes from about 1 million science interactions with Gemini, 186,525 agentic sessions on Google's Antigravity platform, and an inventory of 22,778 specialized AI tools.
It finds that general chat models, coding agents, and specialized AI tools are used for different scientific tasks, and that more than one in ten agentic sessions mention a specialized tool.
The usage data is descriptive, comes from one provider's products outside enterprise terms, and measures whether AI is used for a task, not how well it performs.
The paper also reports a survey of 1,647 scientists (time saved, verification effort, concerns, policy priorities); those results are self-reported opinion and are not distilled here.

## Hooks, with citations

**1. AI is used across most scientific fields and a majority of task types, with large differences between fields.**
The document: "a majority (54%) of the 3,742 tasks at the most detailed level of the taxonomy are covered (37% in Gemini logs, 34% in agentic logs, and 22% in specialized models)" (§4.2, p. 22).
By field: "Computer Science shows the broadest coverage, at 81%", while "Medicine (54%), Biochemistry (49%), and Pharmacology (29%) sit well behind" (§4.2, p. 25).
Relevance: guidance on AI use applies to every research domain, and the tasks without observed AI use are mostly physical ones (sample collection, animal handling, obtaining informed consent; footnote 26, p. 22).
Audiences: governance.

**2. General chat models, coding agents, and specialized AI tools are used for different tasks.**
The document: "This decline in elasticity when we move from the broad tasks to granular ones suggests a strong division of labor between AI systems - they are used to perform different tasks" (§4.1, p. 19).
Specialized tools classify, generate, predict, segment, and detect; agentic sessions formulate, evaluate, analyse, verify, review, and audit (§4.1, p. 22).
Relevance: usage evidence that a general model is one method among several and that specialized models keep their own tasks ([BP-01](../best-practices/01-match-method-to-task.md)); the comparison counts use, not performance.
Audiences: practitioners, providers.

**3. Agentic sessions refer to specialized scientific tools.**
The document: "11.5% of trajectories mention AISTI tools, and just about 2% mention non-CS AISTI tools" (§4.2, p. 25).
The authors add "that a mention does not imply hands-on use" (Appendix 2, p. 57).
Relevance: specialized models come up inside agentic work, which fits the advice to providers to expose them as tools ([BP-01](../best-practices/01-match-method-to-task.md)); a mention count does not show that the agent ran the tool.
Audiences: providers, practitioners.

**4. Agents are used to check digital research work; checks of physical work are rare.**
The document: data audits, software testing, methodological review, and other verification tasks "account for 12.1% of all tasks performed in Antigravity" (§4.3, p. 28).
By contrast, "physical, instrument, and laboratory verification remains rare everywhere" (§4.3, p. 28).
Relevance: checking is an established use of agents, so the line in [BP-08](../best-practices/08-evaluate-tools-before-trust.md) on independent judges applies to a common case; the document does not measure whether these checks are correct.
Audiences: practitioners, providers.

**5. The usage data comes from accounts outside enterprise terms.**
The document: "The sample is drawn exclusively from de-identified, redacted consumer Antigravity trajectories from users who have not opted out of telemetry; Enterprise/Workspace accounts and opted-out traffic are excluded, and all findings are reported strictly in aggregate" (§2.2.2, p. 9).
The Gemini sample likewise "does not currently contain enterprise usage via Google Cloud" (§2.2.1, footnote 6, p. 7).
On what this leaves out: "Scientists in regulated or commercial areas like health sciences or drug discovery could be more likely to use enterprise accounts or specialized solutions, which we cannot observe" (§6.1, p. 41).
Relevance: a worked example that the account tier decides whether the provider can analyse research inputs ([BP-11](../best-practices/11-decide-where-research-data-may-go.md)); here the provider studied about 1.2 million research interactions from accounts outside its enterprise terms, with identifiers removed and results reported in aggregate.
Audiences: practitioners, governance.

## Mapping to practices

| Hook | Supports | In tension with |
|---|---|---|
| 1 | context only | |
| 2 | [BP-01](../best-practices/01-match-method-to-task.md) | |
| 3 | [BP-01](../best-practices/01-match-method-to-task.md) | |
| 4 | context only | |
| 5 | [BP-11](../best-practices/11-decide-where-research-data-may-go.md) | |

No tension with an existing practice.

## Proposed changes to practices

No new practice and no change to any practice statement is proposed.

- [ ] Add this document as a source to [BP-01](../best-practices/01-match-method-to-task.md).
  `ref: library/google-ai-in-science-2026.md`; `locator: "§4.1, pp. 19, 22; §4.2, p. 25"`; `note: "Usage data from one provider's products: at the finest task level, general chat models, coding agents, and specialized AI tools are used for different scientific tasks, and 11.5% of agentic sessions mention a specialized tool. It counts use, not performance."`
  Atom bp1-a1.
- [ ] Add this document as a source to [BP-11](../best-practices/11-decide-where-research-data-may-go.md), and add one bullet to its Examples: a provider studied about 1.2 million research interactions from its chat, search, API, and agent products, with identifiers removed and results in aggregate; enterprise accounts were excluded, and on the agent platform so were users who had opted out of telemetry.
  `ref: library/google-ai-in-science-2026.md`; `locator: "§2.2.1, pp. 7–8; §2.2.2, p. 9; §6.1, p. 41"`; `note: "The provider's own study of how scientists use its products excludes enterprise accounts and, on its agent platform, users who opted out of telemetry. An example of the account tier deciding who else can use research inputs."`
  Atom bp11-a2.
- [x] Add provenance edges with `ref: google-ai-in-science-2026`, stance `supports`, on bp1-a1 and bp11-a2. Applied 2026-12-17.

## Cautions and gaps

Author interest.
The authors work at or with the company whose products supply the usage data, and the paper is not peer reviewed.
Cite its figures as one provider's descriptive evidence.

Use, not performance.
The coverage figures count whether AI is used for a task at all.
The authors state that "a task where AI barely outperforms a human benchmark counts the same as a task where AI achieves ‘superhuman’ performance" (§4.1, p. 18).
Do not cite the coverage or division-of-labour figures as evidence that any tool is fit for a task.

Sample limits.
The usage data covers Gemini products only, excludes enterprise accounts, and identifies scientific work from the content of an interaction without knowing who the user is (§2.2.1, p. 8; §6.1, pp. 41–42).
Classification into the task taxonomy is 21% to 24% accurate at the finest level on synthetic test data (Appendices 2 and 3, pp. 56, 65), which weakens the fine-grained division-of-labour result; the authors discuss this in footnote 21 (p. 19).

Mentions of tools.
The 11.5% figure counts sessions that mention a specialized tool, not sessions in which an agent ran one.

Survey results left out.
Section 5 reports what 1,647 surveyed scientists say about time saved, verification effort, bottlenecks, project risk, concerns, and policy priorities.
These are self-reported answers from a screened non-probability sample (Appendix 4, p. 66) and were not used for hooks, mappings, or provenance edges.
The paper's forward-looking statements, such as general models taking over tasks of specialized tools or agent-run checks making research more reliable, are not backed by its data and were left out for the same reason.

Out of scope.
The paper frames its findings in terms of economic growth and discusses the concentration of tool development by country.
This is context for the practices, not material for them.

Failures.
The document reports no failed or abandoned use of agentic AI, so nothing was added to the failures log.
