# 01 · System Information

> **Fictional case study.** Arcadia Freight Group, its people, vendors, systems, figures and test results are invented for this portfolio. Laws and frameworks referenced are real. Nothing here is legal advice.

| Field | Value |
|---|---|
| Assessment ID | ARC-AIA-REC-01 |
| System | REC-01 AI Recruitment Assistant (from the [AI system inventory](https://github.com/AugustineOzor/arcadia-ai-recruitment-governance)) |
| Assessment period | 7 – 18 December 2026 |
| Prepared by | AI governance lead (author of this repository) |
| Contributors | Head of Talent Acquisition, HR Systems Manager, Group DPO, Employment Counsel, 6 recruiters, HireMatrix product team |
| Template | Structured on Microsoft's [Responsible AI Impact Assessment Template](https://lnkd.in/gf-idJSX), adapted for a deployer of a vendor system |
| Framework links | NIST AI RMF MAP function; ISO/IEC 42005; EU AI Act Article 26 (deployers of high-risk AI) |

## 1. System profile

| Item | Detail |
|---|---|
| System name | AI Recruitment Assistant (REC-01) |
| Vendor | HireMatrix (fictional), "HireMatrix Screen" |
| Arcadia's role | **Deployer.** HireMatrix is the provider |
| Lifecycle stage | In use since March 2025; under review |
| Business owner | Head of Talent Acquisition |
| Executive accountable | Chief People Officer |

## 2. System description

The AI Recruitment Assistant reads every application Arcadia receives, scores how well each candidate fits the job, and decides which candidates a recruiter sees first. Candidates who score below 40 out of 100 are sent an automatic rejection email 72 hours after applying. A chatbot answers candidates' questions about roles, shifts and application status.

| Component | Function | AI technique |
|---|---|---|
| CV parser | Extracts work history, skills and qualifications from CVs | Natural language processing |
| Match scoring | Scores each candidate 0–100 against the job profile | Gradient-boosted ranking model, fine-tuned on Arcadia's 2022–2024 hiring outcomes |
| Auto-shortlist and auto-reject | Top 20 go to the recruiter; below 40 rejected automatically | Thresholds applied to the score |
| Candidate chatbot | Answers questions on the careers site and by message | General-purpose large language model, via the vendor |

## 3. System purpose

Arcadia receives about 142,000 applications a year, mostly for warehouse and driving roles that must be filled quickly. Before the system, recruiters took about 6 days to shortlist for a high-volume vacancy and many applications were never read. The purpose is to **shortlist suitable candidates faster and more consistently**.

## 4. Geography, languages and roles

| Item | Detail |
|---|---|
| Countries | United Kingdom, Ireland, the Netherlands, United States (New Jersey and New York City) |
| Languages | English; Dutch CVs are machine-translated by the vendor before scoring |
| Roles | All roles. 78% of applications are for warehouse operative, HGV driver and van driver roles |

## 5. Deployment

| Item | Detail |
|---|---|
| Mode | Software as a service, integrated with the careers website and the HR information system |
| Hosting | Vendor cloud: EU (Frankfurt) for UK, IE and NL; US (Virginia) for US |
| Users | 46 recruiters and coordinators; candidates (chatbot) |

## 6. Intended uses

| # | Intended use | In scope of this assessment |
|---|---|---|
| U1 | Rank applicants for a vacancy so recruiters review the strongest matches first | ✔ |
| U2 | Automatically reject applicants who clearly do not meet essential requirements | ✔ |
| U3 | Answer candidates' questions and give application status updates | ✔ |

## 7. Supported and unsupported uses

| Use | Status | Reason |
|---|---|---|
| Ranking for high-volume operational roles | Supported by vendor | Vendor has tested on similar roles |
| Ranking for senior or specialist roles (fewer than 20 applicants) | **Unsupported** by vendor documentation | Small applicant pools; but Arcadia uses it for all roles |
| Final hiring decisions | **Restricted** | Must always be made by a person |
| Evaluating existing employees for promotion | **Restricted** | Not designed or assessed for this |
| Video or emotion analysis | **Prohibited** | Separate module (REC-05), switched off |

<!-- nav -->
---

[Home](README.md) · [Stakeholders and Fitness for Purpose →](02-stakeholders-and-fitness-for-purpose.md)
<!-- /nav -->
