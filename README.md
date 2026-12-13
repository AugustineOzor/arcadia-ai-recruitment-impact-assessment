<p align="center">
  <img src="assets/arcadia-ai-recruitment-impact-assessment-banner.jpg" alt="Arcadia Freight Group: AI impact assessment of the AI Recruitment Assistant" width="100%">
</p>

# Arcadia Freight Group · AI Impact Assessment: AI Recruitment Assistant

**Scenario:** an organisation's AI Recruitment Assistant screens CVs and shortlists candidates. This project assesses its risks: **potential bias, privacy risks, impact on candidates and the mitigation controls needed**, structured on Microsoft's Responsible AI Impact Assessment Template.

![Microsoft RAI](https://img.shields.io/badge/Microsoft-RAI%20Impact%20Assessment-1f3a5f)
![NIST AI RMF](https://img.shields.io/badge/NIST-AI%20RMF%20MAP-1f3a5f)
![EU AI Act](https://img.shields.io/badge/EU%20AI%20Act-Annex%20III%204(a)-003399)
![GDPR](https://img.shields.io/badge/GDPR-Art.%2022%20%C2%B7%2035-444)
![NYC LL144](https://img.shields.io/badge/NYC-Local%20Law%20144-6b4f1d)

> **Fictional case study.** Arcadia Freight Group, its people, vendors, systems, figures and test results are invented. Laws and frameworks are real. Nothing here is legal advice.

**Series:** [Step 1 · AI System Inventory](https://github.com/AugustineOzor/arcadia-ai-recruitment-governance) → **Step 2 · AI Impact Assessment**

---

## What was delivered

| Task | Document | Result |
|---|---|---|
| Describe the system | [System information](01-system-information.md) | Profile, purpose, components, intended, unsupported and restricted uses |
| Who is affected and is it fit for purpose? | [Stakeholders and fitness for purpose](02-stakeholders-and-fitness-for-purpose.md) | 10 stakeholder groups; fit for ranking, **not** for automatic rejection |
| **Identify potential bias** | [Bias assessment](03-bias-assessment.md) | 9 bias sources; adverse impact analysis of 61,400 applications; 5 impact ratios below 0.80, lowest 0.58 for women aged 50+ |
| **Assess privacy risks** | [Privacy assessment](04-privacy-assessment.md) | 8 privacy risks (3 High); lawful basis and candidate rights checked |
| **Evaluate candidate impact** | [Candidate impact](05-candidate-impact.md) | Sensitive use confirmed; 7 impacts scored for severity (2 Critical) |
| **Define mitigation controls** | [Mitigation controls](06-mitigation-controls.md) | 16 controls with owners and dates, mapped to Responsible AI goals |
| Decide and sign off | [Goals, decision and sign-off](07-goals-decision-and-sign-off.md) | Continue for ranking only; automatic rejection stopped; 5 conditions |

## Key results

| Measure | Before | After controls |
|---|---|---|
| Candidates rejected with no human review | ~51,000 a year | 0 |
| Impact ratios below 0.80 | 5 | 0 (to be confirmed by independent audit) |
| High privacy risks | 3 | 0 |
| Critical candidate impacts | 2 | 0 |

## Bias at a glance

| Group | Impact ratio |
|---|---|
| Women aged 50+ vs men aged 25–34 | **0.58** |
| Women vs men, driving roles | **0.68** |
| Overseas vs domestic qualifications | **0.71** |
| Aged 50+ vs 25–34 | **0.72** |
| Disability disclosed vs not | **0.79** |
| Ethnic minority vs White | 0.84 |

Below 0.80 indicates possible adverse impact (the four-fifths rule).

## Skills demonstrated

- Running an AI impact assessment with Microsoft's Responsible AI Impact Assessment Template
- Finding bias sources across training data, features, parsing, thresholds and human use
- Adverse impact analysis, including intersectional groups, with stated limits
- Privacy risk assessment for automated decision-making and special category data
- Severity scoring of candidate impacts
- Designing controls mapped to Responsible AI goals, with conditions and sign-off

## Author

**Augustine Ozor** · AI Governance and GRC
[LinkedIn](https://www.linkedin.com/in/augustinetettehozor/) · [Portfolio](https://augustineozor.github.io)
