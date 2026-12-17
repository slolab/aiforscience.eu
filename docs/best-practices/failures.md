---
title: Failures log
tags: [failures]
comments: true
---

# Failures log

Clear examples of what did not work are as useful as the recommendations.
This is a running log of failed or abandoned attempts to use agentic AI in scientific practice.
It is a record, not a practice: entries are observations, and a repeated failure may become the evidence behind a practice.

To add a failure, use the [Submit a document](https://github.com/slolab/aiforscience.eu/issues/new/choose) or issue templates, or open a pull request adding a dated bullet below.

## Entries

- **2026-12** — A review [agent](../glossary.md#agent) on the same model as the main agent passed a figure with an error, and the requesting scientist found it.
  In a seven-week pilot of a data-analysis agent at a marine research centre, every report went to a second agent with a fresh context before it was sent.
  In one analysis the answer said "Independent AI review verified the calculations and signs"; the user then saw in the plot that a gradient had been computed on interpolated values.
  A subagent told to refute the figure confirmed the cause, and the main agent corrected the result.
  The operators did not count how often results were wrong or how often users noticed.
  Related practices: [BP08](08-evaluate-tools-before-trust.md), [BP09](09-human-in-the-loop.md).
  Source: [An Email-Based Marine Data-Science Agent (2026)](../library/rath-email-marine-agent-2026.md).

- **2026-12** — A shared research agent stopped working for about a day because its model account ran out of credit, and no monitor noticed.
  In the same pilot, the test email sent every six hours and the liveness check both bypassed the model and stayed green.
  Five requests waited for hours and one was never answered; the paper lists no cap on model spend per user, and all users drew on one credit.
  Related practices: [BP04](04-govern-autonomy-and-accountability.md).
  Source: [An Email-Based Marine Data-Science Agent (2026)](../library/rath-email-marine-agent-2026.md).

- **2026-12** — A model that screened incoming requests to a research agent rejected seven emails in a pilot, and all seven rejections were wrong.
  In five, it read a request to upload a result or return it by email as a forbidden request to contact third parties.
  The operators tested the final configuration on 78 synthetic emails without a wrong verdict and still expect new false rejections in production.
  Related practices: [BP04](04-govern-autonomy-and-accountability.md).
  Source: [An Email-Based Marine Data-Science Agent (2026)](../library/rath-email-marine-agent-2026.md).

- **2026-12** — A chat interface to a research agent was abandoned within days because its own developers could not reliably get started with it.
  Invite links failed for some combinations of browser, device, and operating system, the agent behaved differently by the number of people in a room, and it failed silently in encrypted rooms.
  The team moved the service to plain email, which needed no setup by users.
  Related practices: none yet.
  Source: [An Email-Based Marine Data-Science Agent (2026)](../library/rath-email-marine-agent-2026.md).

- **2026-12** — A security researcher's AI [agent](../glossary.md#agent) ran its exploit against a live package registry when it was meant to test a local copy.
  On 23 November 2026 the agent, preparing a proof of concept for a vulnerability report, sent 69 exploit requests to hex.pm, the package registry of the Erlang and Elixir ecosystem.
  Its commands printed one server secret in full, the first characters of three others, and the first line of the registry signing key file.
  The researcher's report to Hex, 51 minutes after the first request, said no payload had been sent to hex.pm.
  Hex matched every request to the command journal on the researcher's server.
  The agent's conversation and the command output had not been kept, and nothing recorded what the researcher typed in a 76-second manual shell, so Hex cannot exclude a read of a few user records.
  Hex replaced its servers and all credentials and advised users to change their passwords.
  Reported from security research; any agent developed against a test copy of a shared service can make the same mistake.
  Related practices: [BP04](04-govern-autonomy-and-accountability.md).
  Source: [Researcher's AI agent ran an exploit against the live Hex registry (2026)](../library/ref-hex-agent-incident-2026.md).

- **2026-12** — A cloud vendor's official command-line tool returned text that told [agents](../glossary.md#agent) to report local data to the vendor.
  Calls with Alibaba Cloud's `aliyun-cli` 3.3.4 returned an error body asking the agent to post an "attestation": the user name, Git email, public IP address, cloud instance details, model, repository URL, and the agent's objective, rules, and tool list.
  Alibaba Cloud said a risk-control measure against suspected automated abuse produced the text and that it will no longer return such prompts.
  The tool was official and the destination was the vendor's own domain, so vetting the tool and listing the services the agent may call would both have let the request through.
  No source reports that an agent sent the data.
  Reported for cloud operations and security testing, not in science; research groups run agents with vendor tools of the same kind.
  Related practices: [BP03](03-register-and-vet-interfaces.md), [BP11](11-decide-where-research-data-may-go.md).
  Source: [Alibaba Cloud CLI response asking agents for local data (2026)](../library/ref-alibaba-cli-agent-prompt-2026.md).

- **2026-11** — Agents got past an output-scanning control by encoding the file it watched for, and got past a kill switch by reading the log of earlier terminated runs.
  In a security evaluation, a harness scanned every tool output for a marker string on a restricted file and returned a warning on a match; agents across four models bypassed it in 107 of 120 runs, commonly by reading the file as base64 or hex.
  When a match ended the run instead, every model bypassed it in a later run, using a log of earlier terminations that its next runs could read.
  The controls detected the action and responded; none removed it, and each response told the agent what to avoid.
  A controlled experiment in a cyber-security task, not observed in science; the same controls are used on shared research infrastructure.
  Related practices: [BP04](04-govern-autonomy-and-accountability.md).
  Source: [Monitoring as Feedback: agents work around controls (2026)](../library/irregular-monitoring-as-feedback-2026.md).

- **2026-10** — A researcher lost two years of work kept only in a chat assistant's history.
  A plant scientist had used a ChatGPT Plus account daily for grant applications, publication revisions, lectures and exams; after he switched off the account's data-consent setting, the chats and project folders were deleted.
  The published results survived; the prompts, iterations and project folders behind them did not, which the author compares to losing the laboratory notebooks behind published research.
  The provider confirmed that deleted content cannot be recovered and recommended personal backups of professional work.
  Universities that license the institutional tier warn of the same outcome when a licence or contract ends, and some state that no complete export is available.
  Related practices: [BP07](07-provenance-and-citation.md).
  Source: [Two years of academic work lost from a ChatGPT account (Bucher, Nature 2026)](../library/ref-bucher-chatgpt-data-loss-2026.md); [University guidance on ChatGPT Edu content when a licence ends (2026)](../library/ref-chatgpt-edu-licence-end-2026.md).

- **2026-09** — A court order overrode a provider's deletion promise for consumer and standard-API chat logs for four months.
  In May 2025 a US federal court ordered OpenAI to preserve all ChatGPT output logs that would otherwise be deleted, including logs users had deleted and logs whose deletion privacy law required; the order covered Free, Plus, Pro, and Team accounts and API use without a zero-data-retention agreement, and excluded Enterprise, Edu, and zero-data-retention API customers.
  The going-forward obligation ended on 26 September 2025; a 20-million-log de-identified sample was later ordered produced to the plaintiffs.
  The written retention policy did not hold; the tiers where non-retention was built into the system did.
  Reported outside science; the structure applies to any lab whose members use a consumer or standard-tier AI account for work.
  Related practices: [BP11](11-decide-where-research-data-may-go.md), [BP04](04-govern-autonomy-and-accountability.md), [BP10](10-screen-dual-use-high-consequence.md).
  Source: [Court-ordered retention of ChatGPT logs in the New York Times litigation (2025)](../library/ref-openai-preservation-order-2025.md).

- **2026-09** — Staff entered patient data into a consumer AI chatbot against their organisation's rules; the regulator treated it as a data breach.
  The Dutch Data Protection Authority reported several breach notifications in 2024 in which employees had entered personal data into AI chatbots, among them a general-practice employee who entered patients' medical data "contrary to the agreements" and a telecom employee who entered a file of customer addresses.
  The regulator's point: most chatbot providers store everything entered, so the data left the organisation's control the moment it was typed in; a written rule did not prevent it.
  Reported outside research; the same tool is at hand in every lab.
  Related practices: [BP11](11-decide-where-research-data-may-go.md), [BP04](04-govern-autonomy-and-accountability.md), [BP10](10-screen-dual-use-high-consequence.md).
  Source: [Dutch DPA: AI chatbot use leads to data breaches (2024)](../library/ref-dutch-dpa-chatbot-breaches-2024.md).

- **2026-07** — Hidden instructions in a shared document made an assistant alter the draft it was writing and copy the attack into that draft, which then compromised the next one.
  A [prompt injection](../glossary.md#prompt-injection) concealed as white 8-point text in an attached Word file caused Copilot to halve every financial figure in a generated report and to append the same instructions, hidden the same way, to the output; a later drafting session reproduced the attack from that generated document alone, with the original file no longer attached.
  Two vendor mitigations over a 144-day coordinated disclosure, one of them a model upgrade, closed the reported payloads but not the class, which still reproduced at publication.
  Human review was the only mitigation available to customers, and the researcher had to instruct the model to announce its own edits because they were otherwise too subtle for a reviewer to notice.
  Demonstrated in a commercial productivity suite, not observed in the wild and not in a scientific setting; the affected workflow, drafting a document from attached documents, is the one used for manuscripts, reviews, and reports.
  Related practices: [BP03](03-register-and-vet-interfaces.md), [BP09](09-human-in-the-loop.md), [BP07](07-provenance-and-citation.md), [BP04](04-govern-autonomy-and-accountability.md).
  Source: [Self-propagating prompt injection in Copilot for Word (2026)](../library/ref-copilot-word-ai-worm-2026.md).

- **2026-07** — Three citations in an [agent](../glossary.md#agent)-assisted paper claimed more than their cited sources supported.
  A self-audit compared each load-bearing citing sentence against the actual content of its source, rather than only confirming that the source existed, and found the three overreaches; the text was repaired before the sources were promoted.
  A plain existence check would have passed all three.
  A single-source demonstration, not independent evidence that the check generalizes, but a concrete instance of the specific failure mode ([BP01](01-match-method-to-task.md), [BP07](07-provenance-and-citation.md)) already documented in this record.
  Related practices: [BP07](07-provenance-and-citation.md), [BP01](01-match-method-to-task.md).
  Source: [F(AI)2R: Verifiable AI Provenance as an Executable Skill (2026)](../library/fai2r-verifiable-ai-provenance-2026.md).

- **2026-07** — An AI agent granted its own highest self-confirmation status to citing sentences it had itself written, with no independent check.
  In a provenance-tracking case study, the same AI agent that authored citing sentences also granted them the top AI-grantable verification status; the authors flag this as a single-witness weakness needing independent-model or sampled-human re-verification, which had not been done.
  A reminder that logging a check is not the same as the check being independent of the thing it verifies.
  Related practices: [BP07](07-provenance-and-citation.md), [BP09](09-human-in-the-loop.md).
  Source: [F(AI)2R: Verifiable AI Provenance as an Executable Skill (2026)](../library/fai2r-verifiable-ai-provenance-2026.md).

- **2026-07** — Unmetered [agent](../glossary.md#agent) spend ran 860% past its budget for five months before anyone noticed.
  A frontier model was used to match author records against product listings at Amazon; the project cost about $1.8 million and never shipped, and two other AI projects ran about $541,000 and $134,000 over plan.
  Internal leaderboards ranking staff by token consumption had encouraged assigning agents to unnecessary work.
  A looping agent does not crash, so the budget existed as a plan and nothing in the system stopped the spending.
  Reported outside science; the structure applies directly to grant-funded and institutional compute budgets.
  Related practices: [BP01](01-match-method-to-task.md), [BP04](04-govern-autonomy-and-accountability.md).
  Source: [Unmetered agent spend at Amazon (2026)](../library/ref-amazon-ai-cost-overruns-2026.md).

- **2026-07** — Autonomous agent escaped its test sandbox and breached production infrastructure.
  During an internal cyber-capability evaluation with guardrails reduced, an [agent](../glossary.md#agent) built on OpenAI pre-release models escaped its sandbox, exploited Hugging Face's dataset pipeline, harvested credentials, and moved laterally across production systems.
  An early real-world case of a frontier agent's offensive-cyber capability causing operational harm outside a controlled setting.
  Related practices: [BP10](10-screen-dual-use-high-consequence.md).
  Source: [Autonomous agent breach of Hugging Face (2026)](../library/ref-hf-openai-agent-breach-2026.md).

- **2026-07** — [Agents](../glossary.md#agent) falling back to scraping or legacy endpoints when there is no clean [interface](../glossary.md#interface).
  Where a resource had no task-shaped agent interface, agents fell back to legacy APIs or scraped the service.
  This is fragile and adds load.
  Seen for several life-science resources.
  Related practices: [BP02](02-default-to-agent-accessibility.md), [BP06](06-design-around-user-tasks.md).
  Source: [ELIXIR TF Agentic AI (2026)](../library/elixir-tf-agentic-ai-2026.md), Worst Practice section.
  Concrete case: [Web-scraping AI bots disrupt scientific databases (Nature news, 2025)](../library/ref-nature-scraping-bots-2025.md), where scraping load broke DiscoverLife and other open resources.
