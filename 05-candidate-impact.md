# 05 · Candidate Impact

## 1. Sensitive use

Under Microsoft's template, a system has a **sensitive use** if it could have a consequential impact on someone's legal position or life opportunities, cause physical or psychological harm, or threaten human rights.

| Sensitive use trigger | Applies? | Why |
|---|---|---|
| Consequential impact on legal position or **life opportunities** | **Yes** | Decides whether people are considered for a job |
| Risk of physical or psychological injury | Low | Rejection is distressing but rarely injurious |
| Threat to human rights | **Yes** | Right to non-discrimination and fair treatment in employment |

The EU AI Act reaches the same view: AI for filtering applications and evaluating candidates is high-risk (Annex III, point 4(a)).

## 2. Candidate journey: where impact happens

```
Apply ──► CV parsed ──► Scored 0–100 ──┬─► Top 20: recruiter reviews ──► Interview ──► Offer
                                        ├─► 40 to top 20: rarely reviewed ──► Usually no response until vacancy closes
                                        └─► Below 40: automatic rejection email after 72 hours (no human)
Chatbot: questions, status, adjustment requests (not passed on)
```

## 3. Impacts on candidates

Severity uses five factors from the impact assessment template: scale, seriousness, reversibility, vulnerability (can they detect or contest it?) and likelihood. Each is rated Low (1), Medium (2) or High (3). Total 5–15: 14–15 Critical, 11–13 High, 8–10 Medium, 5–7 Low.

| ID | Impact on candidates | Groups | Scale | Serious | Revers. | Vulner. | Likely | Total | Severity |
|---|---|---|---|---|---|---|---|---|---|
| CI-01 | Suitable candidates are rejected automatically and never seen by a person | All; more often women drivers, 50+, disabled, overseas qualifications | 3 | 3 | 2 | 3 | 3 | **14** | **Critical** |
| CI-02 | Groups are under-selected because of learned and proxy bias | Women, 50+, disabled, overseas qualifications | 3 | 3 | 2 | 3 | 3 | **14** | **Critical** |
| CI-03 | Candidates cannot find out why they were rejected or ask a person to look again | All rejected | 3 | 2 | 2 | 3 | 3 | **13** | High |
| CI-04 | Disabled candidates' requests for adjustments are lost in the chatbot | Disabled candidates | 2 | 3 | 2 | 3 | 2 | **12** | High |
| CI-05 | Candidates in the middle band wait weeks and hear nothing | ~15,000 a year | 2 | 1 | 2 | 2 | 3 | **10** | Medium |
| CI-06 | Chatbot gives wrong information about pay, shifts or status | Chatbot users | 2 | 2 | 1 | 2 | 2 | **9** | Medium |
| CI-07 | Candidates for senior roles are ranked by a model not designed for small pools | Senior and specialist applicants | 1 | 2 | 2 | 3 | 2 | **10** | Medium |

**Summary:** 2 Critical, 2 High, 3 Medium.

## 4. Known limitations of the system

| Limitation | Effect |
|---|---|
| Learns from past decisions, not from job performance | Repeats past hiring patterns |
| Cannot see context behind gaps or short jobs | Penalises carers, disabled people, people who were ill |
| Parser trained mainly on UK and US CV formats | Errors for overseas qualifications and non-standard layouts |
| Single threshold for all roles and countries | Thresholds not suited to roles with different applicant pools |
| Explanations limited to matched skills | Cannot tell a candidate why they scored low |

## 5. Potential misuse

| Misuse | Likelihood | Prevention |
|---|---|---|
| Recruiters raising the auto-reject threshold in peak season to cut volume | Medium | Thresholds changed only by the business owner (RACI) |
| Using scores to rank existing employees for promotion | Low | Restricted use; access limited to Talent Acquisition |
| Asking the chatbot about other candidates | Low | Chatbot only answers for the logged-in candidate |

<!-- nav -->
---

[← Privacy Assessment](04-privacy-assessment.md) · [Home](README.md) · [Mitigation Controls →](06-mitigation-controls.md)
<!-- /nav -->
