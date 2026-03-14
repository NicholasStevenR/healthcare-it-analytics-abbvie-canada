# Project 2: Oncology and Hematology Patient Support Program Analytics

**Employer:** AbbVie Canada | **Role:** Data Analyst, Medical Affairs & RWE
**Methods:** XmR Control Chart (Mean Time-to-Treatment, days) + p-Chart (PSP Enrollment Completion Rate)
**Tools:** Python (numpy, matplotlib), SPC, CADTH Clinical Review, Canadian Cancer Society Hematology Benchmark

---

## Business Context

AbbVie Canada's oncology/hematology portfolio includes Venetoclax (CLL, AML), Imbruvica (CLL, MCL, WM, co-promoted with Janssen), and Navitoclax (clinical programme). Mean time-to-treatment (TTT) and PSP enrollment completion rate are primary oncology access KPIs aligned to CADTH clinical review standards and Canadian Cancer Society hematology treatment benchmarks. This project applied SPC to 24 months of hematology oncology programme data spanning CLL (38.4%), AML (24.4%), MCL (22.4%), and other haematologic malignancies (14.8%) to identify treatment access and PSP quality variation.

---

## XmR Analysis: Mean Time-to-Treatment Initiation (X-bar = 18.4 days)

The Individual (X) chart tracked the mean calendar days from hematological diagnosis confirmation to first Venetoclax/Imbruvica administration. Control limits: X-bar ± 3σ (σ = MR-bar / 1.128).

**Out-of-Control Events:**

1. **Month 4 — COVID-19: Hematology Laboratory Closure (above UCL, 28.8 days):** Provincial COVID restrictions temporarily closed non-urgent hematology laboratory services, disrupting CLL cytogenetics (del17p, TP53 mutation status) and AML FLT3/IDH testing required before Venetoclax/Imbruvica initiation. Mean TTT rose 10.4 days above X-bar as oncologists awaited delayed molecular diagnostic results. AbbVie Canada partnered with specialty laboratories to establish priority queues for haematologic malignancy testing.

2. **Month 13 — AbbVie Oncology Connect Fast-Track Reimbursement Service (below LCL, 11.4 days):** Launch of AbbVie Oncology Connect — a dedicated reimbursement navigation service combining pre-authorisation template preparation, real-time payer status tracking, provincial special access expediting, and direct payer liaison for CLL/AML cases — reduced mean TTT 7.0 days below X-bar. Signal sustained for 7 consecutive months, the longest improvement in the study period. Mean reimbursement decision time fell from 22 days to 8 days.

3. **Month 21 — Venetoclax CLL MURANO Approval Demand Surge (above UCL, 27.8 days):** Health Canada's expanded Venetoclax approval based on MURANO trial data — enabling use in relapsed/refractory CLL following BTK inhibitor therapy — created a diagnostic backlog as haematologists ordered combination biomarker panels (del17p, TP53, BTK resistance mutations) for newly eligible patients. Mean TTT rose 9.4 days above X-bar. AbbVie Canada coordinated with LifeLabs and Dynacare to expand CLL biomarker testing capacity.

---

## p-Chart Analysis: PSP Enrollment Completion Rate (p-bar = 84.4%, n = 300/month)

The p-chart tracked the proportion of newly initiated hematology oncology patients completing PSP enrollment (financial assistance, nursing support, adherence coaching) within 14 days of prescription. UCL/LCL: p-bar ± 3√(p-bar(1−p-bar)/n).

**Out-of-Control Events:**

1. **Month 6 — COVID-19: Clinic Closures and PSP Intake Delay (below LCL, 76.2%):** Reduced hematology clinic staffing during COVID — with oncology nurses redeployed to COVID assessment centres — limited PSP intake touchpoints. Enrollment fell 8.2pp below LCL; average enrollment completion time extended from 4 days to 14 days. AbbVie Oncology Connect activated a fully phone and digital PSP intake pathway within 6 weeks.

2. **Month 15 — Digital PSP Enrollment Portal v2.0 (above UCL, 92.4%):** Launch of a fully digital PSP enrollment portal — enabling patient self-serve application, e-signature consent, automated eligibility verification, and real-time enrollment status tracking — drove completion 8.0pp above UCL. Mean enrollment completion time fell from 8 days to 2 days. Signal sustained for 5 consecutive months; digital portal reduced nurse coordinator time per enrollment from 45 minutes to 8 minutes.

3. **Month 23 — New Hematology Indication: PSP Intake Capacity Gap (below LCL, 75.8%):** The Venetoclax MURANO indication expansion (Month 21 surge) created a new relapsed/refractory CLL patient population with more complex PSP needs (second-line reimbursement criteria, combination therapy co-pays, BTK history documentation). Enrollment fell 8.6pp below LCL as PSP coordinators were unfamiliar with the new indication's eligibility criteria. AbbVie activated indication-specific PSP training modules within 4 weeks.

---

## Key Findings & Impact

- AbbVie Oncology Connect reduced mean reimbursement decision time from 22 to 8 days — at 300 monthly patients, this represents 4,200 aggregate treatment-delay days eliminated, each associated with measurable progression risk in high-acuity CLL and AML populations.
- Digital PSP portal reduced coordinator time per enrollment from 45 to 8 minutes — at 300 monthly enrollments, this represents 185 coordinator hours recovered monthly, equivalent to approximately 1.5 FTE.
- COVID hematology lab TTT signal (Month 4 above-UCL) predicted a 2-month downstream impact on therapy initiation — enabling AbbVie Canada to proactively deploy lab partnership agreements before the backlog created patient harm.
- New indication PSP capacity gap (Month 23 below-LCL) was detected and escalated 6 weeks ahead of the quarterly PSP performance review, enabling indication-specific training deployment before enrollment declined further.
