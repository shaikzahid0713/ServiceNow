# Project Setup & Data Hydration Guide

You have imported the raw CSV data (Users, Policies, Risks, Control Objectives) successfully. However, as a GRC developer, you know that the actual target tables (`sn_grc_profile`, `sn_compliance_control`, `sn_risk_risk`) are heavily reliant on the **Item Generation Engine**.

If you try to execute **Sprint 1 (STRY001001)** right now, you will fail because there are no _Entities_ generated in the system yet to test against.

This guide outlines exactly how to bootstrap the platform so that all 100 User Stories can be tested properly.

---

## Step 1: Data Import (CSV)

_(If you haven't already done this from the `Data/` folder)_

1. Import `Project_2_cmn_department.csv` -> Map to `cmn_department`
2. Import `Project_2_sys_user.csv` -> Map to `sys_user`
3. Import `Project_2_sn_compliance_policy.csv` -> Map to `sn_compliance_policy`
4. Import `Project_2_sn_compliance_control_objective.csv` -> Map to `sn_compliance_control_objective`
5. Import `Project_2_sn_risk_statement.csv` -> Map to `sn_risk_statement`
6. Import `Project_2_sn_compliance_m2m_policy_policy_statement.csv` -> Map to `sn_compliance_m2m_policy_policy_statement`

---

## Step 2: Configure Roles and Personas

Navigate to `sys_user_group` and create the groups listed in the `index.md` Architecture blueprint.

1. Create `GRC Administrators` (Assign Roles: `sn_grc.admin`, `admin`). Add the specific IT Directors from your CSV.
2. Create `Compliance Management Team` (Assign Roles: `sn_compliance.manager`). Add the Legal/Compliance Managers.
3. Create `Risk Management Team` (Assign Roles: `sn_risk.manager`). Add the Security Ops Managers.
4. Create `Internal Audit Team` (Assign Roles: `sn_audit.manager`). Add the Compliance Analysts.

---

## Step 3: Triggering OOB Item Generation (Crucial Step)

To test features like "Retiring an Entity", you first need Entities!

### A. Create the Entity Class

1. Navigate to **GRC Administration > Entity Classes**.
2. Create a Class named "Global Employee".

### B. Create the Entity Type (The Engine)

1. Navigate to **Entity Scoping > Entity Types**.
2. Create a new type called "All Active Employees".
3. Add a new **Entity Filter**:
   - **Table:** `User [sys_user]`
   - **Conditions:** `Active = true`
4. _Wait a few moments._ Navigate to the **Entities** related list. You should see ~950 `sn_grc_profile` records generated based on the CSV data.

### C. Marrying the Data (Generating Controls and Risks)

Now you have Entities, but they don't have Controls or Risks.

1. Navigate to your **Entity Type** ("All Active Employees").
2. Scroll to the **Control Objectives** related list.
3. Click **Edit...** and add all 300 imported Control Objectives.
4. Scroll to the **Risk Statements** related list.
5. Click **Edit...** and add all 300 imported Risk Statements.

**Result:** The Item Generation scheduled jobs will immediately begin churning in the background. It will multiply ~950 Entities by 300 Control Objectives and 300 Risks, generating **Hundreds of thousands of records** in the `sn_compliance_control` and `sn_risk_risk` tables.

_You now have a fully hydrated, massive-scale GRC instance ready for STRY001001!_

---

## Step 4: Storing Update Sets & Code

As you complete Stories, navigate to the specific `Stories/STRY001XXX/` folder on your local machine.
You can safely download your XML Update Sets from your ServiceNow instance and save them directly inside the specific Story folder alongside the `index.md` file.

---

## Step 5: Bootstrapping Advanced Risk (ARA) & Advanced Audit

If you proceed directly to Sprint 3 or Sprint 4, you will lack the underlying frameworks for **Advanced Risk Assessment Methodologies (RAMs)** and **Advanced Audit (Milestones/Timecards)**.

### A. Advanced Risk Setup

You cannot assess a risk without a RAM! OOB qualitative assessments (High/Medium/Low) are insufficient for the backlog.

1. **Activate ARA:** Ensure the `sn_risk_advanced` plugin is active.
2. **Create Risk Factors:** Navigate to **Advanced Risk Assessment > Risk Factors**. Create 3 Manual Factors (e.g., _Financial Impact_ (Currency), _Reputational Impact_ (Choice: Minor/Major), _Likelihood_ (Choice: Rare/Frequent)).
3. **Build the RAM:** Navigate to **Advanced Risk Assessment > Risk Assessment Methodologies**.
   - Create a new RAM named "Enterprise Operational Risk Methodology".
   - Define the Inherent and Residual assessment states.
   - Add your Factors to the Assessment Factor mapping.
   - Define a **Scoring Matrix** (e.g., Minor x Rare = Low, Major x Frequent = Critical).
   - **Publish** the RAM.
4. **Link the RAM:** Navigate to **Entity Classes**, select "Global Employee", and associate this newly published RAM with the class. This enables Advanced Assessments on all employee entities.
5. **Simulate a Risk Event:** Go to **Advanced Risk Assessment > Risk Events**. Manually create 1 test event, mapping it to your "Phishing" Risk and an Entity. This gives you baseline data for the risk decay features in Sprint 3.

### B. Advanced Audit Setup

You must prime the Advanced Audit architecture before executing Sprint 4 features.

1. **Activate Advanced Audit:** Ensure the `sn_audit_advanced` plugin is active.
2. **Create an Audit Plan (Yearly):** Navigate to **Audit > Audit Plans**. Create "FY25 Global Security Plan".
3. **Create the Base Engagement:** Inside the Plan, create an Audit Engagement ("2025 IT Controls Audit").
4. **Scope the Engagement:** Add 10 Employee Entities and 5 Control Objectives to the Engagement scope.
5. **Generate Milestones:** In the Engagement related list, create 3 Milestones: "Planning", "Fieldwork", "Reporting". (This satisfies the prerequisite for Milestone Slippage features).
6. **Assign Resource Plans:** Use the Strategic Portfolio Management (SPM) capabilities on the Engagement form to request 40 hours of an Auditor's time.

**You are now 100% prepared to execute complex custom code against the Advanced Risk and Advanced Audit state machines!**
