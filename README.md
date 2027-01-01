![Awesome AI Data Protection Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome AI Data Protection

## Enterprise AI Data Loss Prevention (DLP), PII Redaction & AI DSPM Ecosystem

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  
*Focused on AI Data Loss Prevention (DLP), LLM PII/PHI Redaction, AI DSPM & Shadow AI Data Governance*  
**Last updated: January 2027**

This repository tracks leading **AI Data Protection SaaS platforms** and **open-source LLM security tools**. These solutions prevent sensitive data (PII, PHI, PCI, source code, and API secrets) from leaking into public LLMs, AI coding assistants, MCP servers, and RAG pipelines, while providing Data Security Posture Management (DSPM) and data lineage visibility across AI training and inference datasets.



**Examples** include Zscaler AI Data Protection, Palo Alto AI Access Security, Netskope, Nightfall AI, Harmonic Security, Lasso Security, WitnessAI, Aim Security, Cyberhaven, and Cyera (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, inline LLM PII redaction proxies, NLP entity anonymization, secret scanning, and sensitive data discovery — ideal for data privacy engineers, InfoSec teams, and AI developers securing enterprise data flows.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)



## 📊 Sector Overview & Market Dynamics

The global AI Data Protection, Data Loss Prevention (DLP), and Data Security Posture Management (DSPM) market is estimated at **$4.5B–$6.5B+ in 2026–2027**, growing rapidly at 20%+ CAGR as enterprises race to govern shadow AI, LLM prompts, and RAG pipelines. The sector is **moderately fragmented**, with incumbent SSE/SASE giants (Palo Alto Networks, Zscaler, Netskope) competing alongside fast-growing AI-native specialists (Cyera, Cyberhaven, Nightfall AI, Harmonic Security, Aim Security) rather than a single winner-take-all monopoly.

## ☁️ SaaS/Hosted Platforms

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





## 🔓 Open-Source GitHub Projects

- **[spaCy](https://github.com/explosion/spaCy)** [![GitHub_Stars](https://img.shields.io/github/stars/explosion/spaCy?style=social&color=white)](https://github.com/explosion/spaCy/stargazers)  
  Industrial-strength NLP library for building custom, high-speed Named Entity Recognition (NER) pipelines tailored to domain-specific sensitive data and PII detection.

- **[Gitleaks](https://github.com/gitleaks/gitleaks)** [![GitHub_Stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers)  
  Fast, lightweight static scanner for detecting hardcoded API keys, tokens, and secrets in prompts, RAG documents, and git repositories.

- **[TruffleHog](https://github.com/trufflesecurity/trufflehog)** [![GitHub_Stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers)  
  High-entropy credential discovery and live secret verification engine across filesystems, git history, S3 buckets, and AI data stores.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Open-source data governance and metadata platform featuring automated spaCy-based PII classification and lineage tracking across 80+ data sources.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Open-source metadata and AI governance catalog supporting automated sensitive data tagging, vector store lineage, and MCP integration.

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Industry-standard open-source framework for detecting, redacting, masking, and anonymizing PII and PHI across text, images, and structured data using NLP and regex recognizers.

- **[Guardrails AI](https://github.com/guardrails-ai/guardrails)** [![GitHub_Stars](https://img.shields.io/github/stars/guardrails-ai/guardrails?style=social&color=white)](https://github.com/guardrails-ai/guardrails/stargazers)  
  Open-source Python framework for adding structural, type, and sensitive-data (PII/secret) validation guardrails to LLM inputs and outputs.

- **[Detect Secrets (Yelp)](https://github.com/Yelp/detect-secrets)** [![GitHub_Stars](https://img.shields.io/github/stars/Yelp/detect-secrets?style=social&color=white)](https://github.com/Yelp/detect-secrets/stargazers)  
  Enterprise-ready secret detection tool designed to prevent new secrets from entering codebases and AI training/RAG corpora.

- **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** [![GitHub_Stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Comprehensive open-source security toolkit offering modular scanners for PII anonymization, secrets detection, ban-topics enforcement, and data leakage prevention.

- **[HoundDog Privacy Code Scanner](https://github.com/hounddogai/hounddog)** [![GitHub_Stars](https://img.shields.io/github/stars/hounddogai/hounddog?style=social&color=white)](https://github.com/hounddogai/hounddog/stargazers)  
  Lightweight Rust-based static code scanner that maps sensitive data flows into logs, storage, third-party APIs, and shadow AI SDKs on every commit.

- **[AI DLP Proxy (aidlp)](https://github.com/fabriziosalmi/aidlp)** [![GitHub_Stars](https://img.shields.io/github/stars/fabriziosalmi/aidlp?style=social&color=white)](https://github.com/fabriziosalmi/aidlp/stargazers)  
  Outbound HTTP/HTTPS Data Loss Prevention gateway built on mitmproxy, FlashText, and Microsoft Presidio that intercepts LLM API traffic and redacts secrets and PII without breaking JSON schemas.

- **[Philter AI Proxy](https://github.com/philterd/philter-ai-proxy)** [![GitHub_Stars](https://img.shields.io/github/stars/philterd/philter-ai-proxy?style=social&color=white)](https://github.com/philterd/philter-ai-proxy/stargazers)  
  Self-hosted PII- and PHI-redacting proxy for OpenAI, Anthropic, Gemini, Bedrock, and Ollama that scrubs sensitive entities before requests leave your network.

- **[Angry Data Scanner](https://github.com/angryscan/angryscan-app)** [![GitHub_Stars](https://img.shields.io/github/stars/angryscan/angryscan-app?style=social&color=white)](https://github.com/angryscan/angryscan-app/stargazers)  
  Cross-platform open-source sensitive data discovery scanner identifying PII, PCI-DSS, and intellectual property across local files, S3 buckets, and databases.

- **[ReDiscovery](https://github.com/redglue/ReDiscovery)** [![GitHub_Stars](https://img.shields.io/github/stars/redglue/ReDiscovery?style=social&color=white)](https://github.com/redglue/ReDiscovery/stargazers)  
  Open-source sensitive data discovery engine combining Apache OpenNLP Named Entity Recognition, dictionaries, and regex to locate personal data across RDBMS and documents.

**Frameworks for building custom systems**: Combine **Microsoft Presidio** + **Gitleaks** (detection & anonymization) with **AI DLP Proxy** or **LLM Guard** (inline LLM traffic enforcement), **Guardrails AI** (output validation), and **OpenMetadata** / **DataHub** (AI/RAG data lineage) for end-to-end open-source AI data protection.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Automated PII/DLP detectors rely on probabilistic NLP and pattern matching and may not catch 100% of sensitive context; organizations should combine inline redaction with zero-data-retention (ZDR) agreements and strict IAM controls.

- Self-hosted open-source solutions require proper TLS termination, access controls, and continuous policy tuning.



---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Data-Protection&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Data-Protection&type=date&legend=top-left)

**Made for data privacy engineers, InfoSec teams, AI architects, and open-source builders.**  

Let's make enterprise AI adoption private, compliant, and leak-free.

## 💖 Support

Thank you for exploring **Awesome-AI-Data-Protection**! If this resource helped you evaluate AI DLP, PII redaction, or AI DSPM tools, please **star**, **fork**, and **share** this repository with your network.

☕ **[Sponsor / Buy me a coffee on GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-AI-Data-Protection&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-AI-Data-Protection_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-AI-Data-Protection_growth.svg">
  </picture>
</a>
