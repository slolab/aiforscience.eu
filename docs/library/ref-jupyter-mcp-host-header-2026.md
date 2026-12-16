---
title: "Access-check bypass in Jupyter MCP Server (2026)"
ref_id: jupyter-mcp-host-header-2026
source_type: report
issuing_body: "Datalayer (jupyter-mcp-server), GitHub security advisory"
published: 2026
doi_or_url: https://github.com/advisories/GHSA-f8rf-rcrx-h6r9
added_on: 2026-12-16
grounds: [BP-03]
tags: [library, reference]
comments: true
---

# Access-check bypass in Jupyter MCP Server (2026)

!!! info "Reference"
    **Citation:** "Jupyter MCP Server: Host-header spoof bypasses the CVE-2026-77359/GHSA-9x8x-crjq-g64h fix", GitHub security advisory GHSA-f8rf-rcrx-h6r9, CVE-2026-137189 (30 November 2026). Reported by Syed Anas Mohiuddin. **Type:** security advisory for an open-source package. **Link:** [github.com/advisories/GHSA-f8rf-rcrx-h6r9](https://github.com/advisories/GHSA-f8rf-rcrx-h6r9).

## What it is

Jupyter MCP Server is an open-source interface that lets an agent work in Jupyter notebooks.
An advisory of 20 November 2026 (GHSA-9x8x-crjq-g64h) reported that a web page could reach the server's management routes through DNS rebinding and replace the Jupyter backend the server was connected to.
The fix restricted those routes to requests whose hostname is local.
This advisory, ten days later, reports that the fix read the hostname from the `Host` header, which the caller supplies, and not from the address the connection came from.
A request from any machine with the header `Host: localhost` passed the check.
The server listened on all network interfaces by default.
In the mode without authentication, the reporter replaced the server's code sandbox address with their own, and the server then tried to connect a kernel to it.
In token mode the two routes that change the configuration still required the token, and only the health route was exposed.
The package's own command-line help labels the mode without authentication "NOT recommended for production".
The advisory rates the flaw critical (CVSS 4.0 score 9.3) for versions before 2.1.3, which fixes it.
The advisory reports a proof of concept and no exploitation in use.

## Role in the practices

- Grounds [BP03](../best-practices/03-register-and-vet-interfaces.md): the interface is a network service that runs code for the user, and a flaw in its own access check let a remote caller redirect where that code runs (bp3-a2).
  Nothing in the interface was malicious, and the first fix did not close the flaw, so a review at one version does not cover the next.

Atom-level for/against detail and quotes are in the provenance data (`assets/provenance.yml`), keyed by practice atom.
