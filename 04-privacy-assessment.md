# 04 · Privacy Assessment

Prepared with the Group DPO. This assessment updates the March 2025 DPIA, which did not cover automatic rejection, the chatbot's model provider or the use of candidate data for model training.

## 1. Scale used

| Score (likelihood × impact, each 1–5) | Rating |
|---|---|
| 15 or more | **High**: must be fixed before the processing continues in its current form |
| 8 to 14 | **Medium**: fix with owner and date |
| Below 8 | **Low**: monitor |

## 2. Privacy risks

| ID | Risk (cause → event → consequence) | Law | L | I | Score | Rating |
|---|---|---|---|---|---|---|
| P-01 | **Because** candidates scoring below 40 are rejected with no human involvement, **there is a risk that** Arcadia makes solely automated decisions with significant effects without the required safeguards, **leading to** unlawful processing, complaints and regulator action | GDPR Art. 22; UK GDPR automated decision-making rules as amended by the Data (Use and Access) Act 2025 | 5 | 4 | **20** | **High** |
| P-02 | **Because** candidates incidentally include health, religion, photos and dates of birth in CVs, **there is a risk that** the model processes special category and age data in scoring, **leading to** unlawful processing and discrimination | GDPR Art. 9; Equality Act | 4 | 4 | **16** | **High** |
| P-03 | **Because** the privacy notice only says "we may use automated tools", **there is a risk that** candidates are not told that AI scores them, how it works or how to ask for a person, **leading to** breach of transparency duties | GDPR Arts. 13–15; EU AI Act Art. 26(11); NYC LL144 notice | 5 | 3 | **15** | **High** |
| P-04 | **Because** the vendor keeps Arcadia's 31,000 historical applications with no deletion date and may use them to improve its shared model, **there is a risk that** candidate data is used for purposes they did not expect, **leading to** breach of purpose limitation and storage limitation | GDPR Art. 5(1)(b) and (e); Art. 28 | 3 | 4 | **12** | Medium |
| P-05 | **Because** scores and auto-reject flags cannot be exported, **there is a risk that** Arcadia cannot answer access requests or explain decisions, **leading to** complaints and regulator action | GDPR Art. 15; EU AI Act Art. 86 (right to explanation, from Dec 2027) | 4 | 3 | **12** | Medium |
| P-06 | **Because** chatbot messages are sent to a third-party AI model provider whose sub-processors are unconfirmed, **there is a risk that** candidate messages are processed outside agreed locations or kept, **leading to** unlawful transfer or retention | GDPR Arts. 28, 44 | 3 | 3 | **9** | Medium |
| P-07 | **Because** chatbot logs, including requests for disability adjustments, are kept for 6 months and are visible to all coordinators, **there is a risk that** health information is over-retained and over-shared, **leading to** a personal data breach | GDPR Arts. 5(1)(c) and (e), 9, 32 | 3 | 3 | **9** | Medium |
| P-08 | **Because** bias testing needs diversity data joined to model scores, **there is a risk that** special category data is joined or accessed insecurely, **leading to** misuse of sensitive data | GDPR Art. 9; Art. 32 | 2 | 4 | **8** | Medium |

**Summary:** 3 High, 5 Medium, 0 Low.

## 3. Lawful basis check

| Processing | Lawful basis | Assessment |
|---|---|---|
| Scoring applications | Steps at the candidate's request before entering a contract | ✔ Appropriate, provided processing is necessary and proportionate |
| Solely automated rejection | Art. 22(2)(a): necessary for entering into a contract | ⚠ Weak. With 142,000 applications human review is costly, but not impossible. Removing auto-rejection is simpler and safer |
| Training the model on past applications | Legitimate interests | ⚠ Balancing test from 2025 did not consider bias in the labels or vendor reuse |
| Diversity monitoring for bias testing | Explicit consent (IE, NL); substantial public interest, equality of opportunity monitoring (UK) | ✔ Appropriate, with strict separation from scoring |
| Chatbot | Legitimate interests | ✔ With a clear notice that it is AI |

## 4. Candidate rights

| Right | Can Arcadia meet it today? |
|---|---|
| To be informed that AI is used | ✘ Generic notice only |
| To access their data, including score | ✘ Scores not exportable |
| To obtain human intervention and contest a decision | ✘ No route |
| To an explanation of the main factors | ✘ Only top 5 matched skills; no reasons for low scores |
| To object to processing based on legitimate interests | ⚠ Possible by email, not signposted |

<!-- nav -->
---

[← Bias Assessment](03-bias-assessment.md) · [Home](README.md) · [Candidate Impact →](05-candidate-impact.md)
<!-- /nav -->
