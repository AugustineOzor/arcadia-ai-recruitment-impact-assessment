# 02 · Stakeholders and Fitness for Purpose

## 1. Stakeholders, benefits and harms

| Stakeholder | Potential benefits | Potential harms |
|---|---|---|
| **All applicants** (~142,000 a year) | Faster responses; every application is at least scored, where before many were never read | Wrongly scored or rejected; no explanation; no person reviews their application |
| **Women applying for driving roles** | Same as above | Lower scores learned from past hiring patterns |
| **Older applicants and career changers** | Same as above | Penalised by "years of recent experience" and "career stability" features |
| **Disabled applicants** | Chatbot available 24/7 | Employment gaps penalised; adjustment requests in chat not passed on |
| **Applicants with overseas qualifications or non-standard CVs** | Same as above | CV parsing errors lower scores |
| **Applicants in New York City** | Same as above | Legal protections (bias audit, notice) not met |
| **People approached through sourcing (REC-03)** | Job opportunities | Profiled without knowing (assessed separately) |
| **Recruiters** (46) | Less time sifting; 40% more vacancies each | Over-reliance on scores; blamed for outcomes they did not decide |
| **Hiring managers** | Faster shortlists | Narrower shortlists that repeat past hiring patterns |
| **Arcadia** | Lower cost per hire; faster time to hire | Discrimination claims, regulatory action, employer brand damage, missed talent |

## 2. Fitness for purpose

| Question | Assessment |
|---|---|
| Does the system do what it is used for? | **Partly.** It ranks applicants quickly. But its definition of a "good" candidate is learned from past recruiter decisions, not from evidence of who performed well in the job |
| Has accuracy been measured for Arcadia's roles? | **No.** The vendor reports accuracy on its own client data only. Arcadia has never checked whether high scorers make better hires |
| Is the auto-reject threshold of 40 justified? | **No.** It was set by the vendor's implementation consultant in 2025. No analysis of who falls below it |
| Is the system used outside its supported uses? | **Yes.** It is used for senior and specialist roles with small applicant pools, which the vendor does not support |

**Conclusion:** the system is fit for **ranking** high-volume applications with human review. It is **not yet fit** for automatically rejecting candidates.

## 3. Technology readiness

The vendor's ranking technology is mature and widely used. Arcadia's **configuration** is not: the fine-tuning on 2022–2024 hiring outcomes, the threshold of 40 and the "career stability" feature have never been tested for Arcadia's population.

## 4. Task complexity

Deciding whether someone can do a job is a **complex judgement** involving context a CV does not show: licences in progress, transferable skills, reasons for gaps. Simple checks (right to work, licence category for driving roles) are suitable for automation. Overall suitability judgements are not.

## 5. Role of humans

| Stage | Today | After this assessment |
|---|---|---|
| Below threshold (score < 40) | **No human review**; automatic rejection | A recruiter reviews before any rejection |
| Middle scores (40 to top 20) | Recruiters rarely look | Recruiters review in score order, with a minimum number reviewed per vacancy |
| Shortlist (top 20) | Recruiter reviews | Unchanged |
| Final decision | Hiring manager after interview | Unchanged |

## 6. Deployment environment

Recruiters handle 30–60 live vacancies each during peak season (October to December). Under that pressure they rarely open low-scoring applications. Any human oversight control must work in peak season, not only on paper.

<!-- nav -->
---

[← System Information](01-system-information.md) · [Home](README.md) · [Bias Assessment →](03-bias-assessment.md)
<!-- /nav -->
