# SonarQube Risk Report Automation (n8n)

## Executive Overview

This repository contains an **automated code quality and risk reporting workflow** built using **n8n**, **SonarQube**, **Generative AI**, and **SendGrid**.

The solution ingests SonarQube project metrics, performs AI-assisted risk analysis, and distributes **executive-ready risk reports** to project stakeholders via email.  
It is designed for **engineering governance**, **quality assurance**, and **delivery leadership visibility**.


---

## Key Capabilities

- Automated ingestion of SonarQube quality metrics  
- Project-wise batch processing  
- AI-driven risk classification and insights  
- Executive-friendly summaries and recommendations  
- Secure email delivery via SendGrid  
- Fully orchestrated no-code / low-code workflow  

---

## High-Level Architecture

```text
Manual Trigger
   ↓
Project Registry (Data Table)
   ↓
Batch Processor
   ↓
SonarQube Metrics Fetch
   ↓
Metrics Normalization
   ↓
AI Risk Analysis (LLM)
   ↓
JSON Validation & Parsing
   ↓
Email Content Generation
   ↓
SendGrid Delivery
```

---

## Metrics Analysed

The workflow consumes the following **SonarQube quality and security indicators**:

- **Bugs**
- **Vulnerabilities**
- **Code Smells**
- **Test Coverage**
- **Duplicated Lines Density**
- **Security Hotspots**

These metrics are consolidated and interpreted into **risk levels**, **key concerns**, and **actionable recommendations** suitable for engineering leadership and governance reviews.

---

## AI Risk Assessment Output (Schema)

The AI service is instructed to return **strict JSON only**, adhering to the following schema:

```json
{
  "risk_level": "LOW | MEDIUM | HIGH",
  "risk_rationale": "string",
  "executive_summary": ["string"],
  "key_risks": ["string"],
  "recommendations": ["string"]
}
```

---

## Prerequisites

| Component      | Requirement                  |
|---------------|------------------------------|
| n8n           | v1.x or later                |
| SonarQube     | v9+                          |
| SendGrid      | Active account               |
| Generative AI | Gemini or compatible LLM API |
| Email         | Verified sender domain       |

---

## Configuration

### 1. Environment Variables

All secrets **must** be injected securely via environment variables or n8n credentials.

```env
SONARQUBE_HOST=https://sonarqube.example.com
SONARQUBE_USERNAME=****
SONARQUBE_PASSWORD=****

GEMINI_API_KEY=****
SENDGRID_API_KEY=****
```

---
## Project Registry

The workflow expects a **project registry data table** containing the following fields:

| Field       | Description                  |
|------------|------------------------------|
| projectKey | SonarQube project identifier |
| pmName     | Project Manager name         |
| pmEmail    | Report recipient email       |

Mock or sample values should be used in public repositories.

---

## Security & Compliance Notes

- No credentials are stored in this repository  
- No production hostnames or email addresses are exposed  
- Workflow is shared as a **template only**  
- Designed to align with:
  - Secure SDLC practices  
  - Least-privilege access  
  - Separation of configuration and code  

---

## Use Cases

- Engineering quality governance  
- CI/CD risk visibility  
- Portfolio-level code health monitoring  
- Proactive technical debt management  
- Leadership-ready reporting automation  

---

## Extensibility

This workflow can be extended to support:

- Slack / Microsoft Teams notifications  
- PDF or dashboard-based reporting  
- Trend and historical analysis  
- Compliance mapping (ISO, SOC, OWASP)  
- CI/CD pipeline integrations  

---

## Disclaimer

This project is provided **for educational and demonstration purposes only**.  
All organization-specific details have been removed or anonymized.

---

## Author

**Shohail Parwej**  
Software Engineering | Cloud | DevOps | Automation



