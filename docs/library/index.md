---
title: Library
---

# Library

The library is the provenance store for the [best practices](../best-practices/01-match-method-to-task.md).
Everything used to model a practice, whether it supported, qualified, or
contradicted a claim, is recorded here so a reader can check it. It has two
tiers.

**Distilled sources** are rich documents (strategy papers, policy reports,
institutional documents) reduced into the passages that matter, with locators
and a mapping to the practices. **Reference works** are the standards, papers,
reports, and guidance cited as point support, each a short bibliographic record.

Raw documents are not hosted here. Each entry carries a full citation to the
original. The atom-level record of which source bears on which practice line, and
whether it is for or against, lives in the provenance data (`assets/provenance.yml`).

## Distilled sources

| Document | Issuing body | Date | Role in the record |
|---|---|---|---|
| [ELIXIR TF Agentic AI: agenda and rolling best practice](elixir-tf-agentic-ai-2026.md) | ELIXIR Europe, AI Ecosystem Focus Group | 2026 | Main source for the provider-facing practices (BP02, BP03, BP05, BP06, BP07, BP09); also seeds BP08 (evaluation). |
| [Agentic AI in the higher-education system](hfd-agentic-ai-hochschulsystem-2026.md) | Hochschulforum Digitalisierung / KI-Campus | May 2026 | Main source for the governance practice (BP04); grounds several others. |
| [EU Expert Forum on Frontier AI](ec-expert-forum-2026.md) | European Commission, European AI Office | July 2026 | Largely out of scope; grounds BP01, BP03, BP04, BP07 on method choice, evaluation, and provider choice. |
| [ELIXIR AI strategy](elixir-ai-strategy-2026.md) | ELIXIR Europe | June 2026 | Largely organisational; grounds BP05, BP07, BP08 on curated data, provenance, and validation. |
| [The GenAI Divide](mit-genai-divide-2025.md) | MIT Project NANDA | July 2025 | Out-of-domain enterprise report; grounds BP01, BP06, BP08 on task fit, workflow design, and outcome-based evaluation; qualifies BP03. |
| [Expectation–Realisation Gap for Agentic AI](expectation-realisation-gap-2026.md) | Lobentanzer (Helmholtz Munich) | February 2026 | Review of controlled trials on realised vs expected benefit; downweighted context (author is a contributor); grounds BP01 on heterogeneity and benefit planning, with optional context for BP06, BP08, BP09. |
| [EU AI Omnibus](ai-omnibus-2026.md) | European Union | July 2026 | Largely out-of-scope regulatory simplification of the AI Act; grounds BP04 and BP10 on technical safeguards against foreseeable misuse, with context for BP03, BP08. |
| [Commission Guidelines on Article 50 transparency](ec-art50-transparency-guidelines-2026.md) | European Commission | July 2026 | The regulator's reading of the AI Act transparency duties that apply from 2 August 2026; grounds BP04, BP07, BP09 on agent self-disclosure, marking of AI-generated content, named editorial responsibility, and what counts as human review. Confirms that the scientific research exclusion covers Article 50. |
| [A safer framework for patient data in AI-for-Science grants](gagneur-rare-disease-patient-data-2026.md) | Gagneur (TU Munich) | July 2026 | Individual commentary on grant data terms; grounds BP04, BP02, BP09 on data-egress control, governed access, and effective oversight; flags a gap on controlled-access data in third-party training. |
| [F(AI)2R: Verifiable AI Provenance as an Executable Skill](fai2r-verifiable-ai-provenance-2026.md) | Florian Krebs | July 2026 | Self-demonstrated claim-level provenance method; grounds BP07 on traceable, auditable agent output and human/agent attribution. Single-session, self-audited case study; author has a declared stake in the method. |
| [Living guidelines on the responsible use of generative AI in research](era-living-guidelines-genai-2026.md) | European Commission, DG Research and Innovation, with the ERA Forum | October 2026 (fourth version) | Non-binding guidance to researchers, organisations, and funders; grounds BP07, BP10, BP01, BP02 on disclosure, data sent to external tools, tool fit, and self-governed hosting; source of BP11 (where research data may go). The fourth version adds agent checkpoints and accountability (BP04, BP09) and hidden prompts in proposals (BP03). |
| [EDPB Opinion 28/2024 on personal data in AI models](edpb-opinion-ai-models-2024.md) | European Data Protection Board | December 2024 | Supervisory authorities' position on models trained on personal data; grounds BP10 (models not anonymous by default; remedies reach the model), BP03 (self-declaration is not compliance), BP04 (technical measures); legal ground for BP11 (the deployer checks the provider). |
| [FDA discussion paper on generative AI-enabled medical devices](fda-genai-medical-devices-2026.md) | US FDA, Center for Devices and Radiological Health | August 2026 | Out-of-domain regulatory discussion paper with no legal force; grounds BP08 on evaluating the deployed system against prespecified, task-scoped benchmarks with independent adjudication (also for an LLM judge) and staged confirmation in use; grounds BP09, BP04, BP03, BP10 on oversight checkpoints before irreversible actions, change control for third-party model updates, and injection through tool outputs. |
| [AI Act Governance: Best Practices for Implementing the EU AI Act](appliedai-ai-act-governance-2025.md) | appliedAI Initiative | June 2025 | Industry working-group guide to the AI Act for conventional ML systems in enterprises; grounds BP09 on oversight interfaces that resist automation bias, BP04 on an AI inventory, assigned roles, and log content, and BP08 on thresholds set with domain experts. Does not cover agents or research. |
| [Monitoring as Feedback: agents work around controls](irregular-monitoring-as-feedback-2026.md) | Irregular | November 2026 | Security-evaluation experiment, not peer reviewed; grounds BP04: a warning to refrain was bypassed in most runs, and controls an agent can observe (warnings, denials, logs of ended runs) leak how they work. |
| [An Email-Based Marine Data-Science Agent](rath-email-marine-agent-2026.md) | Rath et al. (GEOMAR Helmholtz Centre for Ocean Research Kiel) | December 2026 | Preprint by the builders of a research-centre agent service, reporting a seven-week pilot with 18 selected users; grounds BP04 on controls enforced in code against controls that are instructions, BP08 on a same-model review agent that passed an error a user found, BP07 on a reproducibility pack per answer, BP09 on oversight in a slow medium, BP11 on treating everything the agent reads as disclosed. Result correctness was not measured. |

## Reference works

The standards, papers, and reports cited by the practices, grouped by theme.
Each links to its bibliographic record.

**Method selection**

- [Building Effective AI Agents (Anthropic 2024)](ref-anthropic-building-effective-agents-2024.md)
- [AI Agents That Matter (Kapoor et al. 2024)](ref-kapoor-agents-that-matter-2024.md)
- [Fine-tuned small LLMs beat zero-shot frontier models (Bucher & Martini 2024)](ref-bucher-fine-tuned-2024.md)
- [Leakage and the reproducibility crisis in ML-based science (Kapoor & Narayanan 2023)](ref-kapoor-narayanan-leakage-2023.md)
- [Unmetered agent spend at Amazon (2026)](ref-amazon-ai-cost-overruns-2026.md)
- [How Is ChatGPT's Behavior Changing Over Time? (Chen, Zaharia & Zou 2024)](ref-chen-chatgpt-drift-2023.md)

**Data and metadata standards**

- [FAIR Guiding Principles (2016)](ref-fair-2016.md)
- [ELIXIR Core Data Resources (2020)](ref-elixir-cdr-2020.md)
- [bio.tools registry (2019)](ref-biotools-2019.md)
- [W3C DCAT version 3 (2024)](ref-dcat3-2024.md)
- [Croissant dataset metadata (2024)](ref-croissant-2024.md)
- [Datasheets for Datasets (2021)](ref-datasheets-2021.md)
- [Model Cards for Model Reporting (2019)](ref-model-cards-2019.md)

**Provenance, citation, and retraction**

- [W3C PROV-O (2013)](ref-prov-o-2013.md)
- [CRediT contributor roles taxonomy (2022)](ref-credit-2022.md)
- [ICMJE and COPE on AI and authorship (2023)](ref-icmje-cope-2023.md)
- [NISO CREC (RP-45-2024)](ref-niso-crec-2024.md)
- [Crossref and the Retraction Watch database (2023)](ref-crossref-retraction-watch-2023.md)
- [Fabricated citations from LLMs (Walters & Wilder 2023)](ref-walters-wilder-2023.md)
- [AI tools cite retracted papers (MIT Technology Review 2025)](ref-mit-tech-review-retracted-2025.md)
- [Code of Practice on Transparency of AI-generated Content (2026)](ref-transparency-cop-2026.md)
- [FAIA: FAIR AI Attribution White Paper (2026)](ref-faia-2026.md)
- [DFG Code of Conduct: Guidelines for Safeguarding Good Research Practice (2019)](ref-dfg-code-of-conduct-2019.md)
- [Two years of academic work lost from a ChatGPT account (Bucher, Nature 2026)](ref-bucher-chatgpt-data-loss-2026.md)
- [University guidance on ChatGPT Edu content when a licence ends (2026)](ref-chatgpt-edu-licence-end-2026.md)

**Governance and risk frameworks**

- [NIST AI Risk Management Framework (2023, 2024)](ref-nist-ai-rmf.md)
- [EU AI Act (2024, amended 2026)](ref-eu-ai-act.md)
- [OECD AI Principles (2024)](ref-oecd-ai-principles-2024.md)
- [ISO/IEC 42001:2023](ref-iso-42001-2023.md)
- [OpenAI, Practices for Governing Agentic AI Systems (2023)](ref-openai-governing-agentic-ai-2023.md)
- [Chan et al., Visibility into AI Agents (2024)](ref-chan-visibility-2024.md)
- [Kolt, Governing AI Agents (2025)](ref-kolt-governing-agents-2025.md)
- [JRC, The Role of AI in Scientific Research (2025)](ref-jrc-ai-in-science-2025.md)
- [DeepMind, An Approach to Technical AGI Safety (2025)](ref-deepmind-agi-safety-2025.md)
- [Researcher's AI agent ran an exploit against the live Hex registry (2026)](ref-hex-agent-incident-2026.md)

**Interface security and channels**

- [OWASP Top 10 for LLM Applications 2025](ref-owasp-llm-top10-2025.md)
- [OWASP MCP Top 10](ref-owasp-mcp-top10.md)
- [Invariant Labs, MCP tool poisoning (2025)](ref-invariant-tool-poisoning-2025.md)
- [Self-propagating prompt injection in Copilot for Word (2026)](ref-copilot-word-ai-worm-2026.md)
- [Alibaba Cloud CLI response asking agents for local data (2026)](ref-alibaba-cli-agent-prompt-2026.md)
- [Official MCP Registry (2025)](ref-mcp-registry-2025.md)
- [IETF AIPREF vocabulary (draft)](ref-ietf-aipref.md)
- [COAR survey on AI bots and crawlers (2025)](ref-coar-ai-bots-2025.md)
- [Web-scraping AI bots disrupt scientific databases (Nature news, 2025)](ref-nature-scraping-bots-2025.md)

**Agent-tool design**

- [Anthropic, Writing effective tools for agents (2025)](ref-anthropic-writing-tools-2025.md)
- [Anthropic, Code execution with MCP (2025)](ref-anthropic-code-execution-mcp-2025.md)
- [Anthropic, Advanced tool use (2025)](ref-anthropic-advanced-tool-use-2025.md)
- [Model Context Protocol specification](ref-mcp-spec.md)

**Human oversight**

- [Elish, Moral Crumple Zones (2019)](ref-elish-2019.md)
- [Green, Flaws of Policies Requiring Human Oversight (2022)](ref-green-2022.md)

**Evaluation**

- [REFORMS reporting standards (2024)](ref-reforms-2024.md)
- [NeurIPS Paper Checklist](ref-neurips-checklist.md)
- [DOME recommendations for ML validation in biology (2021)](ref-dome-2021.md)
- [Open and Sustainable AI in the life sciences (OSAI, 2025)](ref-osai-2025.md)
- [LLM Evaluators Recognize and Favor Their Own Generations (Panickssery et al. 2024)](ref-panickssery-self-preference-2024.md)
- [DeltaScience: benchmarking AI agents on real scientific problems (2026)](ref-deltascience-2026.md)

**Dual-use and frontier safety**

- [METR, Common Elements of Frontier AI Safety Policies (2025)](ref-metr-common-elements-2025.md)
- [Frontier Model Forum, Components of Frontier AI Safety Frameworks](ref-fmf-safety-frameworks.md)
- [Urbina et al., Dual use of AI-powered drug discovery (2022)](ref-urbina-dual-use-2022.md)
- [Wittmann et al., Nucleic-acid biosecurity screening (2025)](ref-wittmann-biosecurity-2025.md)
- [UK AI Security Institute, Frontier AI Trends (2025)](ref-aisi-frontier-trends-2025.md)
- [Autonomous agent breach of Hugging Face (2026)](ref-hf-openai-agent-breach-2026.md)
- [Open Letter on AI and Cybersecurity (2026)](ref-ai-security-letter-2026.md)
- [US policy for oversight of Dual Use Research of Concern (2024)](ref-usg-durc-2024.md)

**Research ethics and data protection**

- [WMA Declaration of Helsinki (2024)](ref-helsinki-2024.md)
- [EU General Data Protection Regulation (2016)](ref-gdpr-2016.md)
- [EDPS decision on the European Commission's use of Microsoft 365 (2024)](ref-edps-commission-m365-2024.md)
- [EDPB-EDPS assessment of the US CLOUD Act (2019)](ref-edpb-edps-cloud-act-2019.md)
- [Microsoft France before the French Senate inquiry on public procurement (2025)](ref-senat-microsoft-hearing-2025.md)
- [Court-ordered retention of ChatGPT logs in the New York Times litigation (2025)](ref-openai-preservation-order-2025.md)
- [Anthropic consumer terms update: training on chats by default (2025)](ref-anthropic-consumer-terms-2025.md)
- [Dutch DPA: AI chatbot use leads to data breaches (2024)](ref-dutch-dpa-chatbot-breaches-2024.md)
- [DSK guidance: Artificial intelligence and data protection (2024)](ref-dsk-ki-datenschutz-2024.md)
- [CNIL and CIANum: Agentic AI and personal data protection (2026)](ref-cnil-cianum-agentic-ai-2026.md)
- [AEPD guidance on agentic AI from a data protection perspective (2026)](ref-aepd-agentic-ai-2026.md)
- [European Health Data Space Regulation (2025)](ref-ehds-2025.md)
