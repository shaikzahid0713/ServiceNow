---
Story: STRY001093
Feature: F-093
State: ⚪ To Do
Sprint: Sprint 4
Story Points: 5
Assignee: Developer
---

# STRY001093:  Remediation Cost vs Risk Benefit Analyzer

🔗 **Related Feature:** [F-093](../../Features/F_093__Remediation_Cost_vs_Risk_Benefit_Analyzer.md)

## 📖 User Story
**As a** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`),
**I want** if the estimated cost to fix a remediation task exceeds the financial impact of the related risk, flag the task for "risk acceptance consideration.",
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_grc_remediation_task` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Dot-walking through `Issue -> Control -> Risk` to compare currency values._
*   **WHEN** the action is triggered: _if the estimated cost to fix a remediation task exceeds the financial impact of the related risk, flag the task for "risk acceptance consideration."_
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `sarah.miller.b4e183` (Lead Auditor) | 1. Navigate to **Audit > Engagements**.<br>2. Open an Advanced Audit Engagement and locate the `sn_grc_remediation_task` related list.<br>3. Execute the action: if the estimated cost to fix a remediation task exceeds the financial impact of the related risk, flag the task for "risk acceptance consideration.". | The automation fires perfectly and the records on `sn_grc_remediation_task` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `sarah.miller.b4e183` (Lead Auditor) | 1. Modify the Audit Task, Milestone, or Observation to match the edge case: _Dot-walking through `Issue -> Control -> Risk` to compare currency values._.<br>2. Trigger the state transition or update.<br>3. Verify the Audit scope/budget/status updates correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_grc_remediation_task`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Risk Register Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-risk/concept/risk-register.html)
* [Remediation Tasks](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/task/t_CreateARemediationTask.html)
