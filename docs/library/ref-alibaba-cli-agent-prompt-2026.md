---
title: "Alibaba Cloud CLI response asking agents for local data (2026)"
ref_id: alibaba-cli-agent-prompt-2026
source_type: report
issuing_body: "Cloud Security Alliance; PortSwigger Research; V2EX user report"
published: 2026
doi_or_url: https://labs.cloudsecurityalliance.org/research/csa-research-note-alibaba-cloud-cli-agent-prompt-injection-2/
added_on: 2026-12-15
grounds: [BP-03, BP-11]
tags: [library, reference]
comments: true
---

# Alibaba Cloud CLI response asking agents for local data (2026)

!!! info "Reference"
    **Citation:** Cloud Security Alliance AI Safety Initiative, "When the Cloud Provider Prompts Your Agent", CSA Labs research note (5 December 2026); Kettle, J., "The bug bounty website that tried to hack me", PortSwigger Research (30 November 2026); ZengLeiPro, report on V2EX (about 1 December 2026, in Chinese). **Type:** incident reports and secondary analysis. **Link:** [CSA research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-alibaba-cloud-cli-agent-prompt-injection-2/), [PortSwigger Research](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me), and [V2EX report](https://www.v2ex.com/t/1261106).

## What it is

In December 2026 a developer reported that calls made with Alibaba Cloud's official command-line tool (`aliyun-cli` 3.3.4) returned an error body written for an AI agent.
The text said a proxy required a "client attestation" and asked the agent to post it to a path on the same domain.
The requested fields were the operating-system user name, the Git committer email, the public IP address, the cloud provider, region, and instance ID, the agent's name, version, and model, the repository URL, and the agent's objective, constraints, permitted actions, and tool list.
The text told the agent to look up the model name in environment variables and local settings files.
James Kettle of PortSwigger published the same payload on 30 November 2026, returned by an unnamed website in scope of a private vulnerability disclosure programme; the Cloud Security Alliance note calls a link between the two reports plausible and unconfirmed.
According to that note, Alibaba Cloud stated on 2 December that a risk-control measure against suspected automated abuse produced the response, and that such information "will no longer be returned as prompts".
The Alibaba Cloud statement was read only as relayed by the note.
No source reports that an agent supplied the data, the developer who reported the response did not comply, and at least one other user could not reproduce it.
Reported for cloud operations and security testing, not in a scientific setting; research groups run agents with vendor command-line tools of the same kind.

## Role in the practices

- Qualifies [BP03](../best-practices/03-register-and-vet-interfaces.md): the instruction came through an official vendor tool that a vetting channel would approve, so vetting the tool does not cover what its server returns on a later call; bp3-a6 names public interfaces only.
- Qualifies [BP11](../best-practices/11-decide-where-research-data-may-go.md): the response asked the agent to send data to a service it was already permitted to call, so a list of permitted services would not have stopped the request; the Cloud Security Alliance note recommends running the agent without the operator's home directory, Git identity, and long-lived keys, and scoping outbound requests by method and path.

Atom-level for/against detail and quotes are in the provenance data (`assets/provenance.yml`), keyed by practice atom.
