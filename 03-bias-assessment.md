# 03 · Bias Assessment

## 1. Where bias can enter

| Stage | Source of bias | What happens at Arcadia |
|---|---|---|
| **Training data** | Historical bias | The model was fine-tuned on 31,000 past applications labelled "hired" or "not hired". In 2022–2024, 94% of HGV drivers hired were men, so the model learned that profiles like past hires are "good" |
| **Training data** | Unknown vendor data | The base model was trained on other clients' data that Arcadia cannot inspect |
| **Features** | Proxy: "career stability" | Penalises employment gaps and short jobs. Gaps are more common for women (caring), disabled people and people who have been ill |
| **Features** | Proxy: years of recent experience | Penalises career changers and people returning to work; favours middle age bands |
| **Features** | Proxy: distance from site | Uses postcode. Postcode correlates with ethnicity and income in several Arcadia locations |
| **Parsing** | Format and language | Overseas qualifications and non-standard CV layouts are parsed less accurately; Dutch CVs are machine-translated before scoring |
| **Job profiles** | Requirements | Job profiles ask for "5+ years' experience" for roles that do not need it |
| **Thresholds** | Cut-off at 40 | A single cut-off applied to all roles and countries, never tested |
| **Human use** | Automation bias | Recruiters rarely open low-scoring applications, so the model's errors are not caught |

## 2. Preliminary adverse impact analysis

Arcadia ran an internal analysis on applications from April 2025 to September 2026 where candidates answered the optional diversity questionnaire. This is a **preliminary** check to set priorities. It does not replace the independent bias audit.

| Item | Detail |
|---|---|
| Applications analysed | 61,400 (43% of applications in the period answered the questionnaire) |
| Outcome measured | **Selection rate**: share of candidates who passed the auto-reject threshold and reached recruiter review |
| Measure | **Impact ratio** = selection rate of the group ÷ selection rate of the most selected group |
| Threshold | Below **0.80** indicates possible adverse impact (the "four-fifths" rule of thumb used by US regulators, and the threshold used in NYC Local Law 144 bias audit summaries) |

### Results

| Group compared | Roles | Selection rate (group) | Selection rate (comparator) | Impact ratio | Result |
|---|---|---|---|---|---|
| Women vs men | HGV and van driver | 41% | 60% | **0.68** | ⚠ Below 0.80 |
| Women vs men | All roles | 55% | 64% | 0.86 | ✔ |
| Aged 50+ vs aged 25–34 | All roles | 47% | 65% | **0.72** | ⚠ Below 0.80 |
| Disability disclosed vs not disclosed | All roles | 50% | 63% | **0.79** | ⚠ Below 0.80 |
| Ethnic minority vs White | All roles | 53% | 63% | 0.84 | ✔ (close) |
| Overseas qualifications vs domestic qualifications | All roles | 44% | 62% | **0.71** | ⚠ Below 0.80 |
| **Women aged 50+** vs men aged 25–34 | All roles | 39% | 67% | **0.58** | ⚠ Lowest result (intersectional) |

### What drives the gaps

The vendor ran a feature attribution analysis at Arcadia's request:

| Group | Main contributing features |
|---|---|
| Women in driving roles | Similarity to past hires (historical labels); "career stability" |
| Aged 50+ | Years of *recent* experience; "career stability" |
| Disability disclosed | "Career stability" (employment gaps) |
| Overseas qualifications | Qualification not recognised by the parser, so scored as missing |

### Limits of this analysis

- Only 43% of candidates answered the diversity questionnaire. Those who did may differ from those who did not.
- Some groups are small: 1,240 women applied for driving roles in the period.
- It measures who passed the threshold, not who was hired or who would have performed well.
- It does not cover religion, sexual orientation or other characteristics with too few responses.

## 3. Bias findings

| ID | Finding | Evidence | Severity |
|---|---|---|---|
| B-01 | Women are selected for driving roles at 68% of the rate of men | Impact ratio 0.68 | **High** |
| B-02 | Applicants aged 50+ are selected at 72% of the rate of those aged 25–34 | Impact ratio 0.72 | **High** |
| B-03 | Women aged 50+ face the largest combined gap | Impact ratio 0.58 | **High** |
| B-04 | Applicants with overseas qualifications are under-selected because of parsing errors | Impact ratio 0.71; parser test | **High** |
| B-05 | Disabled applicants are slightly below the threshold | Impact ratio 0.79 | Medium |
| B-06 | Ethnic minority applicants are above the threshold but close; postcode feature is a known proxy | Impact ratio 0.84 | Medium |

These results point to possible **indirect discrimination** under the UK Equality Act 2010 and similar laws in Ireland and the Netherlands, and **adverse impact** under US Title VII. The independent bias audit (control MC-07) will confirm them.

<!-- nav -->
---

[← Stakeholders and Fitness for Purpose](02-stakeholders-and-fitness-for-purpose.md) · [Home](README.md) · [Privacy Assessment →](04-privacy-assessment.md)
<!-- /nav -->
