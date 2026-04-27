# ServiceNow Org-GRC Project

Welcome! This is a **hands-on learning project** (meaning: you learn by doing) for building a complete **GRC** system on ServiceNow.

> **GRC** stands for **Governance, Risk, and Compliance**.
> - **Governance** means "the rules that decide how an organization is run."
> - **Risk** means "things that could go wrong."
> - **Compliance** means "following rules and laws."

---

## What You Will Build

You will build a GRC system for a made-up company group in the **Tech / IT Services** industry. The group has three companies:

| Company | Type | Example Role |
|---|---|---|
| Nebula Tech Holdings | Parent company | Owns the other two companies |
| Nebula SaaS Solutions | Software product company | Makes cloud software |
| Nebula Consulting Services | IT services company | Helps other companies with IT |

You will also build:

- **30 departments** (like HR, Finance, Engineering) across the three companies.
- **500 employees** with managers, job roles, and seats in those departments.
- A full GRC program on top of that structure: policies, risks, audits, issues, and dashboards.

> **Dashboard** means "a screen that shows many numbers and charts in one place," like the dashboard in a car shows speed and fuel.

---

## Why Org-GRC Is Different From Regular GRC

Most GRC projects talk about risks in a general way. This project is different because every risk, rule, and audit is about **people and the organization**:

- A **policy** says: "An employee can Work From Home only 2 days per month."
- A **risk** says: "If a key engineer leaves suddenly, a project will slow down."
- An **audit** says: "Check if payroll records match the labor law."

> **Payroll** means "the record of who gets paid, how much, and when."
> **Audit** means "a careful check to see if rules are being followed."

So this project mixes **HR** (Human Resources — the team that handles employees) with **GRC**.

---

## Project Layout

```text
ServiceNow-Org-GRC-Project/
├── README.md                    <-- You are here
├── PROGRESS.md                  <-- Track which stories you finished
├── PROMPT.md                    <-- One prompt to give other AI tools for feedback
├── FEEDBACK-TEMPLATE.md         <-- The format that feedback files follow
├── CONCEPT-STORY-MAP.md         <-- Which concepts each story teaches
├── GLOSSARY.md                  <-- Simple meaning of every hard word used
│
├── Concepts/
│   ├── Technical/               <-- ~30 ServiceNow platform concepts
│   └── HR-GRC/                  <-- ~25 domain concepts (HR + GRC)
│
├── Interview-Questions/
│   ├── Technical-Interview-Questions.md
│   └── HR-GRC-Interview-Questions.md
│
└── Stories/
    ├── STRY0001-load-company-data/
    │   ├── STRY0001.md          <-- The story (the work to do)
    │   ├── DATA0001.csv         <-- Sample data to import (if needed)
    │   └── Feedback/            <-- Your feedback files go here (created on demand)
    ├── STRY0002-...
    └── ... (170 stories total)
```

---

## Five Phases

| Phase | What You Build | Story Count |
|---|---|---|
| 1. Foundation | Companies, departments, employees, positions, org hierarchy | 30 |
| 2. Policy & Compliance Management (PCM) | HR policies, attestations, compliance frameworks | 40 |
| 3. Risk + Advanced Risk | Risk register, KRIs, risk treatments, advanced analytics | 40 |
| 4. Audit + Advanced Audit | Audits, findings, workpapers, quality review | 40 |
| 5. Integration | Unified dashboards, cross-module flows, board reports | 20 |
| **Total** | | **170** |

---

## How To Use This Project

1. Open a ServiceNow **Personal Developer Instance (PDI)** running **Washington DC** or newer.
   > **PDI** means "your own free ServiceNow playground for learning."
2. Open `PROGRESS.md` and read the first story: `STRY0001`.
3. Read the story's **Applicable Concepts** and study those concept files first.
4. Do the work on your PDI. Follow the **Acceptance Criteria** and **Testing Steps**.
5. When done, copy `PROMPT.md` into any AI tool (ChatGPT, Claude, Gemini) and paste your work. Ask it to review.
6. Save the AI's feedback inside the story's `Feedback/` folder using the name format in `FEEDBACK-TEMPLATE.md`.
7. Tick the box in `PROGRESS.md` and move to the next story.

---

## Ground Rules For Learners

- **Do not skip concepts.** Each story builds on the last.
- **Do the testing steps.** If a test fails, fix it before moving on.
- **Use Update Sets.** Every story tells you the Update Set name to use.
  > **Update Set** means "a package that holds all your changes so you can move them to another instance."
- **Do not worry about speed.** The hours shown are estimates, not a race.

## Design Rule: OOB First, Custom Only When Needed

This project **extends** out-of-the-box (OOB) ServiceNow tables instead of replacing them. That means:

| Kind of record | Table we use | Why not a custom table? |
|---|---|---|
| Company | `core_company` (OOB) + `u_*` custom fields | CMDB, HRSD, Incident routing all already understand `core_company`. |
| Department | `cmn_department` (OOB) + `u_*` custom fields | Same — used across the whole platform. |
| Employee | `sys_user` (OOB) + `u_*` custom fields | `sys_user` is THE user table. You cannot log in without it. |
| GRC scope record | `sn_grc_profile` (OOB, from GRC plugin) | OOB GRC already ties policies/risks/audits to `sn_grc_profile`. |
| Policy | `sn_compliance_policy` (OOB PCM) | OOB PCM has workflows, attestation links, and reporting for free. |
| Control | `sn_compliance_control` (OOB PCM) | Same. |
| Control Objective | `sn_compliance_control_objective` (OOB PCM) | Same. |
| Authority Document | `sn_compliance_authority_document` (OOB PCM) | Same. |
| Citation | `sn_compliance_citation` (OOB PCM) | Same. |
| Attestation | `sn_compliance_attestation` (OOB PCM) | Same. |
| Risk | `sn_risk_risk` (OOB Risk) | OOB Risk has scoring, treatments, appetite for free. |
| Risk Assessment | `sn_risk_risk_assessment` (OOB Risk) | Same. |
| Risk Treatment | `sn_risk_risk_treatment` (OOB Risk) | Same. |
| Key Risk Indicator | `sn_risk_advanced_indicator` (OOB Advanced Risk) | Same. |
| Risk Scenario | `sn_risk_advanced_scenario` (OOB Advanced Risk) | Same. |
| Audit Engagement | `sn_audit_engagement` (OOB Audit) | OOB Audit has lifecycle, findings, workpapers for free. |
| Audit Finding | `sn_audit_finding` (OOB Audit) | Same. |
| Audit Observation / Task | `sn_audit_observation`, `sn_audit_audit_task` (OOB) | Same. |

**Custom tables** (prefix `u_org_*`) are created **only** when OOB has no fit. In this project that is a short list:

- `u_org_position` — job roles (there is no base-platform position table outside paid HR plugins).
- `u_org_wfh_request` — Work-From-Home requests (policy enforcement example).
- `u_org_policy_violation` — tracked breaches of internal HR policy.
- `u_org_investigation` — confidential HR investigations (misconduct/harassment).
- A few supporting logging/history tables.

**Rule of thumb**: If an OOB table already describes the real-world thing, extend it with `u_*` fields. Do not duplicate it.

---

## Need Help?

- Every unknown word has a simple meaning in `GLOSSARY.md`.
- Every concept has a simple explanation with pictures (diagrams) in `Concepts/`.
- Every story has step-by-step **Testing Steps** so you know what "done" looks like.

Ready? Open `PROGRESS.md` and start with **STRY0001**.
