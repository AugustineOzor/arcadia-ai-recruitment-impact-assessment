# 06 · Mitigation Controls

Each control addresses specific bias findings (B), privacy risks (P) and candidate impacts (CI). The last column maps to the goals of Microsoft's Responsible AI Standard: **A** accountability, **T** transparency, **F** fairness, **RS** reliability and safety, **PS** privacy and security, **I** inclusiveness.

## Controls

| ID | Control | Addresses | Type | Owner | Due | Goal |
|---|---|---|---|---|---|---|
| MC-01 | **Stop automatic rejection.** A recruiter reviews every candidate below the threshold before any rejection; rejection emails only after review | P-01, CI-01, CI-03 | Preventive | Head of Talent Acquisition | **21 Dec 2026** | A5, F2 |
| MC-02 | **Remove the "career stability" feature** from scoring | B-01, B-02, B-03, B-05 | Preventive | HR Systems Manager with HireMatrix | 31 Jan 2027 | F2 |
| MC-03 | **Replace "years of recent experience"** with job-relevant skills, licences and certificates; review all job profiles for unnecessary experience requirements | B-02, B-03 | Preventive | Head of Talent Acquisition | 28 Feb 2027 | F2 |
| MC-04 | **Remove distance-from-site** as a scoring feature; ask candidates which sites they can travel to instead | B-06 | Preventive | HR Systems Manager | 31 Jan 2027 | F2 |
| MC-05 | **Redact before scoring**: names, photos, dates of birth, addresses and health or religious information removed before the model sees a CV | B-01 to B-06, P-02 | Preventive | HR Systems Manager with HireMatrix | 31 Mar 2027 | F2, PS1 |
| MC-06 | **Fix parsing of overseas qualifications**: equivalence table for common qualifications; parser accuracy test on 500 CVs, including overseas and non-standard formats; target ≥ 95% field accuracy | B-04 | Preventive | HR Systems Manager | 31 Mar 2027 | F1 |
| MC-07 | **Independent bias audit** before scoring is used to filter candidates again, then every 12 months: impact ratios by sex, age, ethnicity, disability and intersections; summary published for NYC roles | B-01 to B-06 | Detective | Head of Talent Acquisition | First audit by 31 Mar 2027 | F2, RS3 |
| MC-08 | **Quarterly adverse impact monitoring** using diversity data joined to scores in a secure analysis environment; impact ratio below 0.80 triggers investigation within 20 working days | B-01 to B-06, P-08 | Detective | AI governance lead | From Q2 2027 | F2, RS3 |
| MC-09 | **Tell candidates.** Notice on every advert and application page that AI scores applications, the main factors, and how to ask for a person to review; NYC notice at least 10 business days before use | P-03, CI-03 | Preventive | Group DPO | 28 Feb 2027 | T2, T3 |
| MC-10 | **Human review on request.** Any candidate can ask for a person to review their application; answered within 10 working days | P-01, CI-03 | Corrective | Head of Talent Acquisition | 28 Feb 2027 | A5, T1 |
| MC-11 | **Adjustments route.** Chatbot passes any mention of adjustments or disability to a coordinator within 1 working day; adjustments question on the application form; alternative ways to apply | CI-04, P-07 | Preventive | Head of Talent Acquisition | 31 Jan 2027 | I1, PS1 |
| MC-12 | **Vendor data terms.** Contract addendum: no use of Arcadia data to train the shared model; delete the 2022–2024 training copy after retraining; confirm chatbot model provider and sub-processors | P-04, P-06 | Preventive | Head of Procurement | 31 Mar 2027 | PS1, A1 |
| MC-13 | **Exportable decisions.** Score, main factors and decision exported for every candidate and kept 12 months for access requests and audits | P-05 | Detective | HR Systems Manager | 31 Mar 2027 | T1, RS3 |
| MC-14 | **Recruiter training and override logging.** Training on reading scores and automation bias; recruiters review a minimum of 30 applications per vacancy beyond the top 20 in score order; reasons recorded when they shortlist against the score | CI-05, B-01 to B-06 | Preventive | Head of Talent Acquisition | 31 Jan 2027 | A5 |
| MC-15 | **Chatbot data limits.** Logs kept 3 months, not 6; adjustment conversations visible only to the assigned coordinator; monthly accuracy check of 100 conversations | P-07, CI-06 | Preventive | HR Systems Manager | 31 Jan 2027 | PS1, RS1 |
| MC-16 | **Restrict to supported uses.** Scoring not used to rank vacancies with fewer than 20 applicants | CI-07 | Preventive | Head of Talent Acquisition | 31 Jan 2027 | A3 |

## Before and after

| Area | Before controls | Expected after controls |
|---|---|---|
| Bias findings below 0.80 | 5 (B-01 to B-05) | 0, confirmed by independent audit (MC-07) |
| High privacy risks | 3 (P-01, P-02, P-03) | 0 (P-01 removed by MC-01; P-02 reduced by MC-05; P-03 by MC-09) |
| Critical candidate impacts | 2 (CI-01, CI-02) | 0 |
| Candidates rejected with no human review | ~51,000 a year | 0 |

## Re-scored privacy risks after controls

| Risk | Before | Controls | After |
|---|---|---|---|
| P-01 Automated rejections | 5 × 4 = 20 | MC-01, MC-10 | 1 × 4 = 4 |
| P-02 Special category data in scoring | 4 × 4 = 16 | MC-05 | 2 × 4 = 8 |
| P-03 Candidates not informed | 5 × 3 = 15 | MC-09 | 1 × 3 = 3 |
| P-04 Vendor reuse of training data | 3 × 4 = 12 | MC-12 | 1 × 4 = 4 |
| P-05 Decisions not exportable | 4 × 3 = 12 | MC-13 | 1 × 3 = 3 |
| P-06 Chatbot sub-processors | 3 × 3 = 9 | MC-12 | 1 × 3 = 3 |
| P-07 Over-retained health data in chat | 3 × 3 = 9 | MC-11, MC-15 | 1 × 3 = 3 |
| P-08 Insecure bias-testing data | 2 × 4 = 8 | MC-08 (secure environment) | 1 × 4 = 4 |

P-02 stays Medium because candidates will still include personal details that redaction may miss; MC-08 monitoring checks for effects.

<!-- nav -->
---

[← Candidate Impact](05-candidate-impact.md) · [Home](README.md) · [Goal Applicability, Decision and Sign-off →](07-goals-decision-and-sign-off.md)
<!-- /nav -->
