---
layout: default
title: AI Security & Verifiable Governance Lab
---

# AI Security & Verifiable Governance Lab
**Principal Investigator:** HariHara Prasad Muvvala · Sr. Staff Software Architect  
**GitHub:** [github.com](https://github.com) · **Connect:** [linkedin.com](https://linkedin.com)


---

## Research Charter
Enterprise AI failures rarely stem from model weights alone—they happen at system boundaries: unverified tool invocations, cross-tenant retrieval leakage, prompt injection across Model Context Protocol (MCP) connectors, and missing audit lineage.

This lab publishes open-source threat models, deterministic guardrail architectures, regulatory telemetry mappings, and reproducible evaluation harnesses for high-consequence AI systems.

---

## Active Research Streams

### 1. Adversarial Threat Modeling & Boundary Defense
* Mapping **MITRE ATLAS** and **OWASP Top 10 for LLMs** across data ingestion, RAG pipelines, and multi-agent tool execution.
* *Status:* Active (`01-threat-matrices/`)

### 2. Compliance-as-Code & Auditable Telemetry
* Translating **NIST AI RMF 1.0 (AI 600-1)** and **ISO/IEC 42001** controls into deterministic runtime logs and CI/CD release gates.
* *Status:* Scheduled (`02-governance-controls/`)

### 3. Systems Security Literature Synthesis
* Structured architectural critiques of peer-reviewed findings from **IEEE SaTML** and **USENIX Security**.
* *Status:* Scheduled (`03-literature-syntheses/`)

### 4. Reproducible Guardrail Benchmarks
* Open-source evaluation harnesses measuring **Attack Success Rate (ASR)**, **False Positive Rate (FPR)**, **p95 Latency Overhead**, and **Audit Completeness**.
* *Status:* Scheduled (`04-benchmarks-and-code/`)
