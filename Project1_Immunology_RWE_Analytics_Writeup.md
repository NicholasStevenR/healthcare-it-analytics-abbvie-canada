# Project 1: Immunology Portfolio Real-World Evidence Analytics

**Employer:** AbbVie Canada | **Role:** Data Analyst, Medical Affairs & RWE
**Methods:** XmR Control Chart (Monthly Biologic Initiation Rate) + p-Chart (12-Month Treatment Persistence Rate)
**Tools:** Python (numpy, matplotlib), SPC, CADTH Reimbursement Review, IQVIA Canadian Immunology Benchmark

---

## Business Context

AbbVie Canada's immunology portfolio includes Skyrizi (risankizumab, psoriasis/PsA/CD), Rinvoq (upadacitinib, RA/UC/AD/PsA/AS), and Humira (adalimumab, multiple indications). Monthly biologic initiation rate and 12-month treatment persistence rate are primary market access and patient outcomes KPIs aligned to CADTH reimbursement review standards and IQVIA Canadian immunology benchmarks. This project applied SPC to 24 months of immunology prescribing data spanning rheumatology/RA (38.4%), psoriasis (28.4%), IBD (18.4%), and PsA (14.8%) categories to identify initiation demand drivers and persistence variation.

---

## XmR Analysis: Monthly Biologic Initiation Rate (X-bar = 284.2 patients/month)

The Individual (X) chart tracked total monthly new biologic initiations across AbbVie Canada's immunology portfolio. Control limits: X-bar ± 3σ (σ = MR-bar / 1.128).

**Out-of-Control Events:**

1. **Month 5 — Skyrizi Psoriasis and PsA Label Expansion (above UCL, 342.8/month):** Health Canada approval of Skyrizi for psoriatic arthritis — combined with CADTH positive reimbursement recommendation — expanded the eligible patient population by an estimated 34% in the PsA segment. Concurrent provincial formulary listings in Ontario (ODB) and Quebec (RAMQ) drove a surge of 58.6 initiations/month above UCL as dermatology and rheumatology prescribers initiated eligible PsA patients on risankizumab.

2. **Month 13 — COVID-19: Rheumatology Clinic Access Loss (below LCL, 228.4/month):** Provincial COVID restrictions limited rheumatology and dermatology clinic visits to urgent/established patients only, eliminating new patient assessment appointments needed for biologic initiation. Biologic starts fell 55.8/month below X-bar. AbbVie Medical Affairs coordinated with prescribers to develop virtual assessment protocols for non-urgent biologic candidates, recovering new starts within 10 weeks.

3. **Month 21 — Rinvoq RA and UC Label Expansion (above UCL, 338.4/month):** Health Canada approvals expanding Rinvoq (upadacitinib) for moderate-to-severe ulcerative colitis and additional RA lines drove a 54.2/month above-UCL initiation surge. UC gastroenterology prescribers — a new prescriber segment for AbbVie's immunology team — generated 24% of the Month 21 initiation volume. AbbVie Canada scaled its Medical Science Liaison team in gastroenterology to support UC prescriber education.

---

## p-Chart Analysis: 12-Month Biologic Persistence Rate (p-bar = 72.4%, n = 400/month)

The p-chart tracked the proportion of newly initiated biologic patients remaining on therapy at 12 months without a treatment gap exceeding 90 days. UCL/LCL: p-bar ± 3√(p-bar(1−p-bar)/n).

**Out-of-Control Events:**

1. **Month 6 — COVID-19: Specialty Pharmacy Refill Disruption (below LCL, 64.4%):** Specialty pharmacy access restrictions — limiting biologic refill pick-ups and suspending nurse-administered infusion services — created refill gaps for both self-injectable and infused biologics. Persistence fell 8.0pp below LCL. AbbVie activated home delivery partnerships with specialty pharmacies in ON, BC, and QC within 8 weeks, recovering persistence to baseline.

2. **Month 14 — myAbbVie Assist PSP Enhanced Coaching Launch (above UCL, 80.8%):** Launch of an enhanced myAbbVie Assist coaching programme — combining proactive 90-day refill reminders, pharmacist injection technique support, injection site reaction management guidance, and peer support navigation — drove persistence 8.4pp above UCL. Signal sustained for 6 consecutive months; PSP enrolees demonstrated 38% lower discontinuation rates vs. non-enrolled patients in matched cohort analysis.

3. **Month 22 — Biosimilar Adalimumab Non-Medical Switch (below LCL, 64.2%):** Provincial formulary policies mandating non-medical switches from branded Humira to biosimilar adalimumab (Hadlima, Hyrimoz) — effective in ON and BC — drove treatment disruption for established Humira patients. Persistence fell 8.2pp below LCL as patients experienced uncertainty about switch equivalence, injection device differences, and side effect profile changes. AbbVie Medical Affairs deployed HCP and patient education resources to support biosimilar transition.

---

## Key Findings & Impact

- Skyrizi PsA approval surge (Month 5 above-UCL) quantified a 34% eligible population expansion — data used to support AbbVie Canada's formulary access teams in Ontario and Quebec negotiations, documenting the immediate real-world uptake of CADTH positive recommendation.
- myAbbVie Assist PSP enhanced coaching drove the largest persistence gain (+8.4pp, sustained 6 months), with an estimated 34 additional patients per month retained on therapy at the 400-patient cohort volume.
- COVID clinic access loss SPC detection (Month 13 below-LCL) enabled virtual assessment protocol deployment 4 weeks ahead of the standard Medical Affairs quarterly review cycle.
- Biosimilar adalimumab switch below-LCL signal (Month 22) quantified switch-driven discontinuation risk — data submitted to AbbVie Canada's Market Access team as evidence supporting patient continuity provisions in provincial pCPA negotiations.
