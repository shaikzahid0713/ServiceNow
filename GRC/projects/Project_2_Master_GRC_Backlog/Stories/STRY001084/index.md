---
Story: STRY001084
Feature: F-084
State: ⚪ To Do
Sprint: Sprint 4
Story Points: 5
Assignee: Developer
---

# STRY001084:  Finding Severity Matrix Auto Assigner

🔗 **Related Feature:** [F-084](../../Features/F_084__Finding_Severity_Matrix_Auto_Assigner.md)

## 📖 User Story
**As a** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`),
**I want** calculate issue severity automatically: `severity = (impact of control) x (count of related failures)`. hide the severity field from manual auditor input.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_grc_issue` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Data Policy lock down combined with Before Insert/Update calculation scripts._
*   **WHEN** the action is triggered: _calculate issue severity automatically: `severity = (impact of control) x (count of related failures)`. hide the severity field from manual auditor input._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `sarah.miller.b4e183` (Lead Auditor) | 1. Navigate to **Audit > Engagements**.<br>2. Open an Advanced Audit Engagement and locate the `sn_grc_issue` related list.<br>3. Execute the action: calculate issue severity automatically: `severity = (impact of control) x (count of related failures)`. hide the severity field from manual auditor input.. | The automation fires perfectly and the records on `sn_grc_issue` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `sarah.miller.b4e183` (Lead Auditor) | 1. Modify the Audit Task, Milestone, or Observation to match the edge case: _Data Policy lock down combined with Before Insert/Update calculation scripts._.<br>2. Trigger the state transition or update.<br>3. Verify the Audit scope/budget/status updates correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_grc_issue`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [GRC Issues Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/concept/c_Issues.html)
