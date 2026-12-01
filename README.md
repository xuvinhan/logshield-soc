# LogShield-SOC

**Benchmarking and Defending Against Log-Borne Indirect Prompt Injection in LLM-Assisted SOC Triage Pipelines**

## Overview

Modern Security Operations Centers (SOCs) increasingly rely on LLM-based agents to triage SIEM alerts, summarize incidents, and filter false positives. However, attackers control numerous fields ingested into security logs (e.g., `HTTP User-Agent`, `DNS queries`, `Windows CommandLine`, `SSH usernames`, `PowerShell comments`).

**LogShield-SOC** is a 1-year independent security research project investigating **log-borne indirect prompt injection**—where adversarial instructions embedded inside attacker-controlled telemetry manipulate AI SOC agents into misclassifying real intrusions as benign (*Alert Suppression*).

## Research Goals

1. **Reproducible SOC Lab:** An Infrastructure-as-Code pipeline (`Sysmon/Auditd -> SIEM -> LLM Triage Agent`).
2. **Benchmark (`SOC-LogInject-Bench`):** Adversarial telemetry dataset grounded in MITRE ATT&CK techniques to measure Attack Success Rate (ASR) across open-weight and API LLMs.
3. **Defense Middleware (`LogShield`):** A low-latency preprocessing and verification layer sitting between the SIEM and the AI triage agent.
4. **Evaluation & Technical Report:** Quantitative analysis of ASR reduction, triage F1-score, and latency/token overhead.

## 1-Year Roadmap

- **Q1 — Literature Review & Baseline Lab:** Survey prompt injection & AI-SOC research; deploy SIEM + baseline LLM triage agent.
- **Q2 — Attack Taxonomy & Benchmark:** Build adversarial log injection test cases across 10–15 MITRE ATT&CK techniques; measure baseline ASR.
- **Q3 — Defense Design & Adaptive Testing:** Implement `LogShield` middleware and evaluate against adaptive attacks.
- **Q4 — Reproducibility & Publication:** Final benchmarks, documentation, demo, and technical paper.

## Status

`Q1 — In Progress` (Repository initialized).
