# 🔒 HIPAA-Compliant AI Deployment Framework

A production-style governance framework for deploying AI systems in regulated healthcare environments — covering PHI de-identification, audit logging, data lineage tracking, and vendor BAA assessment.

## 🔍 What This Project Does

Healthcare AI deployments must comply with HIPAA Security and Privacy Rules. This framework provides reusable components for:

1. **PHI De-identification** — HIPAA Safe Harbor method removing all 18 PHI identifiers
2. **Audit Logging** — Timestamped, tamper-evident log of every data access event
3. **Data Lineage Tracking** — Step-by-step record of data transformations through the AI pipeline
4. **Vendor BAA Checklist** — 15-item assessment before granting vendor PHI access

## 🏥 Framework Components

### 1. HIPAA Safe Harbor De-identification
| PHI Field | Treatment |
|---|---|
| Names | `[REMOVED]` |
| SSN, Phone, Email | `[REMOVED]` |
| Street Address, City | `[REMOVED]` |
| ZIP Code | First 3 digits only (`420**`) |
| Dates | Year only (`1990`) |
| Patient ID | SHA-256 hashed |
| Provider/Hospital | Coded ID (`PROVIDER_001`) |
| State, Diagnosis, Claim Amount | Preserved for analytics |

### 2. Audit Logging
### 3. Data Lineage
Tracks 5 pipeline stages:
- Raw Data Ingestion → PHI Validation → De-identification → Model Training → Export

### 4. Vendor BAA Checklist
15 items across 4 categories:
- Legal (BAA signed, breach notification terms)
- Security (SOC 2, encryption, MFA, pen testing)
- Privacy (minimum necessary, data retention)
- AI Governance (explainability, bias testing, human oversight)

## 🗂️ Project Structure

## ⚙️ Setup

```bash
pip install pandas numpy faker
```

Then open `hipaa_ai_governance_framework.ipynb` and run cells top to bottom.

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| PHI Generation | Faker |
| De-identification | Python hashlib + pandas |
| Audit Logging | Python JSON + datetime |
| Data Lineage | Custom Python class |
| BAA Assessment | pandas + JSON |

## 📋 HIPAA Compliance References

- **Safe Harbor De-identification** — 45 CFR 164.514(b)
- **Audit Controls** — HIPAA Security Rule 45 CFR 164.312(b)
- **Minimum Necessary Standard** — 45 CFR 164.502(b)
- **Business Associate Agreements** — 45 CFR 164.308(b)

## 👩‍💻 Author

**Neha Pannala** — AI Engineer | Healthcare & Consulting Domain  
[LinkedIn](https://linkedin.com/in/neha-pannala) · [GitHub](https://github.com/Nehareddy30)
