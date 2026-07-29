# Hi, I'm Ankit Verma 👋

Backend Software Engineer with 3+ years of experience building Python
microservices for payroll systems, banking integrations, and data
pipelines — alongside Microsoft Power Platform development.

I've built and maintain 30+ production microservices (FastAPI, Flask)
handling secure, API-driven workflows: a payroll engine processing
400–500 workers per run, an encrypted banking integration handling
300–400 monthly disbursements, and ETL pipelines ingesting 40,000–50,000
record batches. More recently I've been integrating LLM-based automation
(Anthropic Claude API, CrewAI) into operations tooling — with a strong
focus on making agent actions safe and auditable, not just functional.

## 🔧 Tech Stack

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/-Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Power Automate](https://img.shields.io/badge/-Power%20Automate-0066FF?style=flat-square&logo=microsoftpowerautomate&logoColor=white)
![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)

## 📌 Pinned Projects

### [secure-payroll-api](https://github.com/ankitverma1996/secure-payroll-api)
A FastAPI microservice demonstrating production payroll-system patterns:
OAuth2 client-credentials auth, decimal-correct financial math, hybrid
AES/RSA encryption for payment payloads, and per-record batch tracking
for disbursement. Fully tested (`pytest`), with CI running on every push.

### [safe-llm-agent](https://github.com/ankitverma1996/safe-llm-agent)
A tiered-permission pattern for LLM agents that can take real actions.
The model can propose a mutation or a payment, but a human must approve
it with a code before it executes — with pending approvals persisted to
disk so a restart can never silently re-execute an unconfirmed action.

### [data-pipeline-etl](https://github.com/ankitverma1996/data-pipeline-etl)
An ETL pipeline for messy batch data: strict per-row validation with
specific rejection reasons, type-safe KPI aggregation, and batched
writes with per-batch retry and failure isolation — patterns used for
processing large real-world data batches reliably.

## 🌐 Elsewhere

- **Portfolio:** [ankitverma.dev](https://ankitverma1996.github.io/ankitverma.dev/)
- **LinkedIn:** [linkedin.com/in/ankitverma1996](https://linkedin.com/in/ankitverma1996)
- **Email:** ankitknp0@gmail.com

---

📫 Open to backend engineering roles and interesting contract work —
feel free to reach out.
