# Mamdouh Aamer

**Cybersecurity Engineer | SOC Analyst | Threat Detection | Python • LightGBM • NetFlow • SIEM/SOAR**

Cybersecurity engineering graduate from **Sana'a University, Faculty of Computer Science**, based in Sana'a, Yemen. I build end-to-end security platforms that turn raw telemetry into actionable detection and response workflows.

[سيرة وأعمال أولية](https://maar711-portfolio.myworkspace-0540.chatgpt.site)

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![LightGBM](https://img.shields.io/badge/LightGBM-4.x-02569B?logo=lightgbm&logoColor=white)](https://lightgbm.readthedocs.io/)
[![Flask](https://img.shields.io/badge/Flask-3.x-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=111)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Elasticsearch](https://img.shields.io/badge/Elasticsearch-8.17-005571?logo=elasticsearch&logoColor=white)](https://www.elastic.co/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

---

## Featured Projects

### SOC IDS v2 — Threat Intel Platform
Flow-based intrusion detection platform using LightGBM binary + multiclass models, with a Flask dashboard, CLI/Python API, automated reports, and SIEM/SOAR/XDR integrations.

**Highlights**
- Detects **12 attack classes** (SYN Flood, CodeRed/Red Worm, ICMP Smurf, UDP Flood, LAND, W32/Blaster, ICMP Flood, HTTP Flood, SMB Exploit, Reaper Worm, SMTP Brute Force, UDP Port 0 anomaly).
- **99.51% recall** at **1.39% FPR**
- **92.44% F1-Score**
- **0.9918 PR-AUC**
- 39.6M NetFlow records processed; 22 engineered features.
- Integrations: Splunk, QRadar, Microsoft Sentinel, Elastic, XSOAR, SOAR, Swimlane, CrowdStrike, Defender, SentinelOne.

**Stack:** Python, LightGBM, Scikit-learn, Pandas, Flask, Joblib, Docker, NetFlow.

- Repository: https://github.com/maar711/soc-ids-v2
- Release: https://github.com/maar711/soc-ids-v2/releases/tag/v1.0.0

---

### SIME SOC Platform — Central Security Monitoring & Log Management
Team graduation project (Sana'a University) that collects, decodes, normalizes, stores, searches, alerts on, and hands off security events across a structured SOC pipeline.

**Highlights**
- Supports **8 source families** (Windows, Linux, network devices, firewalls, web servers, applications, databases, DNS/DHCP/VPN).
- Normalizes events into a single **ECS** schema with a `soc.*` root.
- PostgreSQL 16 for metadata + Elasticsearch 8.17 for search and ILM.
- Rule-based pre-alerts, React dashboard, RBAC with **7 roles**, audit log, and DLQ for failed records.
- **1,234 unit tests** and **60 integration tests**; **21/21** project goals achieved.
- Normalization performance: **P95 = 0.170 ms** for 1,000 events.
- HMAC-SHA256 handoff to downstream SOC projects.

**Stack:** Python 3.12, FastAPI, PostgreSQL, Elasticsearch, React 18, TypeScript, Vite, Wazuh, Syslog-ng, Filebeat, Docker, GitHub Actions.

- Repository: https://github.com/maar711/soc-platform

---

## Other Projects

| Project | Description |
|---|---|
| [Cybersecurity Simulation Platform (SaaS Research)](https://github.com/maar711/cybersecurity-simulation-platform-research_-Saas) | Cybersecurity simulation platform research project built with TypeScript. |
| [Enterprise Network Monitoring System](https://github.com/maar711/enterprise-network-monitoring-system) | Enterprise network monitoring system for traffic, devices, and operational health. |
| [Certificate Platform — SSL](https://github.com/maar711/certificate-platform) | Python-based SSL certificate platform for certificate handling and lifecycle management. |
| [Model Detection Attack in Network](https://github.com/maar711/Model-Detection-attack-in-network) | Machine learning model for detecting network attacks using flow-level features. |

---

## Technical Skills

**Security:** Network Security, SOC Operations, Threat Detection, Incident Response, IDS/IPS, NetFlow, MITRE ATT&CK  
**Networking:** TCP/IP, Cisco CCNA 1–3, Wireshark, Linux  
**Programming & ML:** Python, Pandas, NumPy, Scikit-learn, LightGBM, Flask, FastAPI  
**Data & Search:** PostgreSQL, Elasticsearch, SQL  
**Frontend & Tooling:** React, TypeScript, Git/GitHub, Docker, GitHub Actions  
**Other:** AI-assisted development (Vibe Coding), Advanced English

---

## Education

**Sana'a University — Faculty of Computer Science**  
BSc in Computer Science — Cybersecurity Track  
Sana'a, Yemen  
Expected graduation: 2026

---

## Certifications & Training

- Cisco CCNA 1, 2, 3 — Cisco Networking Academy
- Advanced Diploma in English
- Computer Skills Certificate
- Python Programming Certificate
- eJPT Coursework — INE / eLearnSecurity
- Machine Learning Course

---

## Open to

**SOC Analyst** · **Cybersecurity Engineer** · **Cybersecurity Officer** · **Threat Detection Engineer**

On-site · Hybrid · Remote — Sana'a, Yemen and remote opportunities.

---

## Contact

- GitHub: https://github.com/maar711
- LinkedIn: https://www.linkedin.com/in/maar711
- Email: 7110mo@gmail.com
