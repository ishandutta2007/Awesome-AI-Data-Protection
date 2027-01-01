# Awesome-AI-Data-Protection

## Top AI Data Protection Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on AI Data Loss Prevention (DLP), PII/PHI Redaction, AI DSPM & Shadow AI Data Governance*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **AI Data Protection**. These tools prevent sensitive data (PII, PHI, PCI, source code, and API secrets) from leaking into public LLMs, coding assistants, MCP servers, and RAG pipelines, while providing Data Security Posture Management (DSPM) and lineage visibility across AI training and inference datasets.



**Examples** include Zscaler AI Data Protection, Palo Alto AI Access Security, Netskope, Nightfall AI, Harmonic Security, Lasso Security, WitnessAI, Aim Security, Cyberhaven, and Cyera (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, inline LLM PII redaction proxies, NLP entity anonymization, secret scanning, and sensitive data discovery — ideal for data privacy engineers, InfoSec teams, and AI developers securing enterprise data flows.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global AI Data Protection, Data Loss Prevention (DLP), and Data Security Posture Management (DSPM) market is estimated at **$4.5B–$6.5B+ in 2026–2027**, growing rapidly at 20%+ CAGR as enterprises race to govern shadow AI, LLM prompts, and RAG pipelines. The sector is **moderately fragmented**, with incumbent SSE/SASE giants (Palo Alto Networks, Zscaler, Netskope) competing alongside fast-growing AI-native specialists (Cyera, Cyberhaven, Nightfall AI, Harmonic Security, Aim Security) rather than a single winner-take-all monopoly.

## SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Palo Alto AI Access Security](https://paloaltonetworks.com)** | Inline AI visibility and data protection suite that discovers shadow AI usage, assesses app risk scores, and prevents sensitive data exfiltration across enterprise LLM traffic. | ~$5/user/mo ($60/user/yr est. list) | 30-day VM-Series trial / guided Prisma Access PoC | ~$120B+ market cap / ~$8.5B+ ARR |
| **[Zscaler AI Data Protection](https://zscaler.com)** | Zero-trust AI data security solution inspecting prompts, responses, and file uploads in real time to enforce DLP policies, block unsanctioned GenAI apps, and isolate browser-based AI sessions. | ~$6/user/mo ($72/user/yr est. bundle) | Secure AI Starter Pack (passive detect/monitor PoV) | ~$30B+ market cap / ~$2.5B+ ARR |
| **[Netskope (SkopeAI)](https://netskope.com)** | Cloud-native SSE and AI DLP platform offering context-aware data classification, real-time prompt coaching, and granular access controls for generative AI and SaaS copilots. | ~$15/user/mo ($180/user/yr est.) | Self-paced hands-on labs & guided enterprise PoC | ~$7.5B valuation / ~$600M+ ARR |
| **[Cyera](https://cyera.io)** | AI-native Data Security Posture Management (DSPM) platform that continuously discovers, classifies, and secures sensitive data across cloud storage, vector databases, and AI training pipelines. | ~$35,000/yr est. (enterprise DSPM) | Guided enterprise demo & PoV via sales | ~$3B valuation / ~$100M+ ARR |
| **[Cyberhaven](https://cyberhaven.com)** | AI-powered Data Detection and Response (DDR) and DLP platform tracing full data lineage from source files to AI prompts to block sensitive IP exfiltration. | ~$30,000/yr est. (mid-market avg) | Short-term Proof of Value (PoV) via sales | ~$488M valuation / ~$50M+ est. rev |
| **[Nightfall AI](https://nightfall.ai)** | AI-native Data Loss Prevention (DLP) platform using deep-learning detectors to discover, classify, and redact PII, credentials, and sensitive IP across LLM APIs, browsers, and SaaS apps. | ~$25,000/yr est. (mid-market avg) | 7-day Proof of Value (PoV) via sales | ~$100M+ valuation / ~$20M est. rev |
| **[Aim Security](https://aim.security)** | Enterprise AI governance and data protection suite securing employee GenAI adoption, internal AI agents, and RAG knowledge bases against data exposure and privacy breaches. | ~$25,000/yr est. (enterprise) | Customized Proof of Value (PoV) via sales | ~$100M+ valuation / ~$15M est. rev |
| **[WitnessAI](https://witness.ai)** | Enterprise AI enablement and security platform providing shadow AI discovery, inline prompt/response DLP enforcement, and compliance auditing across employee AI interactions. | ~$20,000/yr est. (enterprise) | Guided demo & private cloud marketplace PoC | ~$50M+ valuation / ~$10M est. rev |
| **[Harmonic Security](https://harmonic.security)** | AI data protection platform leveraging small language models to understand data context, prevent sensitive corporate data leaks into GenAI tools, and guide employees toward safe AI usage. | ~$20,000/yr est. (200-user min) | Guided demo & sales-led evaluation environment | ~$40M+ valuation / ~$8M est. rev |
| **[Lasso Security](https://lasso.security)** | Comprehensive GenAI security and data governance gateway protecting enterprise LLM usage, developer coding assistants, and RAG data pipelines against data leakage and policy violations. | ~$15,000/yr est. (enterprise) | Guided demo & sales-led evaluation | ~$30M+ valuation / ~$5M est. rev |





## Open-Source GitHub Projects



- **[Microsoft Presidio](https://github.com/data-privacy-stack/presidio)**  

  Industry-standard open-source framework for detecting, redacting, masking, and anonymizing PII and PHI across text, images, and structured data using NLP and regex recognizers.



- **[AI DLP Proxy (aidlp)](https://github.com/fabriziosalmi/aidlp)**  

  Outbound HTTP/HTTPS Data Loss Prevention gateway built on mitmproxy, FlashText, and Microsoft Presidio that intercepts LLM API traffic and redacts secrets and PII without breaking JSON schemas.



- **[Occludra AI Security Gateway](https://github.com/occludra/gateway)**  

  Self-hosted, OpenAI-compatible AI firewall and proxy providing inline PII redaction, secret leak prevention, prompt injection blocking, and SIEM audit logging.



- **[Philter AI Proxy](https://github.com/philterd/philter-ai-proxy)**  

  Self-hosted PII- and PHI-redacting proxy for OpenAI, Anthropic, Gemini, Bedrock, and Ollama that scrubs sensitive entities before requests leave your network.



- **[HoundDog Privacy Code Scanner](https://github.com/hounddogai/hounddog)**  

  Lightweight Rust-based static code scanner that maps sensitive data flows into logs, storage, third-party APIs, and shadow AI SDKs on every commit.



- **[Pipelock](https://github.com)**  

  Open-source AI agent egress firewall scanning mediated HTTP, MCP, and WebSocket traffic for sensitive data exfiltration, SSRF, and unauthorized tool calls.



- **[AegisGate](https://github.com)**  

  Drop-in open-source security gateway for LLM APIs and coding agents (Cursor, Claude Code, Codex) featuring PII redaction, output sanitization, and audit trails.



- **[Tamga](https://github.com)**  

  Self-hosted LLM privacy proxy that blocks, masks, or routes personal data and secrets before prompts reach external model APIs for GDPR and KVKK compliance.



- **[Veilgate](https://github.com/topics/pii-protection)**  

  Open-source TypeScript PII and DLP redaction firewall for LLM pipelines featuring reversible tokenization and deterministic policy checks.



- **[PasteGuard](https://github.com)**  

  Local-first privacy proxy for browser chat, AI APIs, and coding agents that intercepts and redacts personal information and credentials before transmission.



- **[LLM Guard (Protect AI)](https://github.com)**  

  Comprehensive open-source security toolkit offering modular scanners for PII anonymization, secrets detection, ban-topics enforcement, and data leakage prevention.



- **[Piiano Vault](https://github.com)**  

  Open-source privacy vault that isolates sensitive personal fields behind tokenized references so LLMs and RAG pipelines process tokens instead of raw PII.



- **[OpenMetadata](https://github.com)**  

  Open-source data governance and metadata platform featuring automated spaCy-based PII classification and lineage tracking across 80+ data sources.



- **[DataHub](https://github.com)**  

  Open-source metadata and AI governance catalog supporting automated sensitive data tagging, vector store lineage, and MCP integration.



- **[Angry Data Scanner](https://github.com/angryscan/angryscan-app)**  

  Cross-platform open-source sensitive data discovery scanner identifying PII, PCI-DSS, and intellectual property across local files, S3 buckets, and databases.



- **[ReDiscovery](https://github.com/redglue/ReDiscovery)**  

  Open-source sensitive data discovery engine combining Apache OpenNLP Named Entity Recognition, dictionaries, and regex to locate personal data across RDBMS and documents.



### Additional Strong Open-Source Options



- **[Gitleaks](https://github.com)** for scanning prompts, RAG documents, and repositories for hardcoded API keys, tokens, and secrets.

- **[TruffleHog](https://github.com)** for high-entropy credential discovery and live secret verification across filesystems and data stores.

- **[Hawk-Eye](https://github.com)** for multi-source PII and secret scanning across cloud buckets, databases, and OCR images.

- **[OpenDLP](https://github.com/topics/sensitive-data-security)** for centralized, agent-based and agentless sensitive data discovery across enterprise systems.

- **[spaCy](https://github.com/explosion/spaCy)** for building custom, high-speed Named Entity Recognition (NER) pipelines tailored to domain-specific sensitive data.



**Frameworks for building custom systems**: Combine **Microsoft Presidio** + **Gitleaks** (detection & anonymization) with **AI DLP Proxy** or **Occludra Gateway** (inline LLM traffic enforcement), **Piiano Vault** (tokenization), and **OpenMetadata** (AI/RAG data lineage) for end-to-end open-source AI data protection.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Automated PII/DLP detectors rely on probabilistic NLP and pattern matching and may not catch 100% of sensitive context; organizations should combine inline redaction with zero-data-retention (ZDR) agreements and strict IAM controls.

- Self-hosted open-source solutions require proper TLS termination, access controls, and continuous policy tuning.



---



**Made for data privacy engineers, InfoSec teams, AI architects, and open-source builders.**  

Let's make enterprise AI adoption private, compliant, and leak-free.
