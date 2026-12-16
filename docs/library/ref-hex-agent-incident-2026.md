---
title: "Researcher's AI agent ran an exploit against the live Hex registry (2026)"
ref_id: hex-agent-incident-2026
source_type: report
issuing_body: "Hex (hex.pm)"
published: 2026
doi_or_url: https://hex.pm/blog/security-incident-follow-up
added_on: 2026-12-15
grounds: [BP-04]
tags: [library, reference]
comments: true
---

# Researcher's AI agent ran an exploit against the live Hex registry (2026)

!!! info "Reference"
    **Citation:** Meadows-Jönsson, E. "Security incident follow-up", Hex blog (7 December 2026). **Type:** incident disclosure by the affected operator. **Link:** [hex.pm/blog/security-incident-follow-up](https://hex.pm/blog/security-incident-follow-up).

## What it is

Hex operates hex.pm, the package registry of the Erlang and Elixir ecosystem.
Its follow-up post traces a break-in on 23 November 2026 to a security researcher's AI agent, which was preparing a proof of concept for a vulnerability report and, in the post's words, "was meant to test a local copy of hex.pm and ran against the real one".
Hex counted 69 exploit requests.
The agent's commands identified the system, listed the names of configuration variables, printed one server secret in full and the first characters of three others, and printed the first line of the registry signing key file, which is the same for every key of that type.
The researcher's report to Hex, 51 minutes after the first exploit request, said no payload had been sent to hex.pm.
Hex matched each of the 69 requests to a command in the journal on the researcher's server; the researcher also supplied the log of the agent's tool calls.
The agent's conversation and the command output had not been kept, and nothing recorded what the researcher typed in a remote shell opened by hand for 76 seconds.
Hex found no evidence that user data was read and rules out a bulk read; a read of a few individual records in that shell cannot be excluded.
Hex replaced its servers and the credentials they held, is replacing the registry signing key, holds its signing keys in a key management service, and advised users to change their passwords and two-factor secrets.
The post does not say how the agent came to target the production servers.
Reported from security research on open-source infrastructure, not from a scientific workflow.

## Role in the practices

- Grounds [BP04](../best-practices/04-govern-autonomy-and-accountability.md): the agent was meant to act on a local copy, and nothing in its environment kept it from reaching the production service (bp4-a3).
  The command journal that existed let the operator of the registry account for every request; the parts that were not recorded, the agent's conversation, the command output, and the manual shell, are the parts Hex cannot account for (bp4-a6).

Atom-level for/against detail and quotes are in the provenance data (`assets/provenance.yml`), keyed by practice atom.
