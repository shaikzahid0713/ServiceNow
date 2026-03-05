---
Story: STRY001092
Feature: F-092
State: ⚪ To Do
Sprint: Sprint 4
Story Points: 5
Assignee: Developer
---

# STRY001092:  Audit Rating Auto Calculator

🔗 **Related Feature:** [F-092](../../Features/F_092__Audit_Rating_Auto_Calculator.md)

## 📖 User Story
**As a** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`),
**I want** the engagement rating is calculated at closure: 0 critical issues = "satisfactory", 1-3 = "needs improvement", >3 = "unsatisfactory".,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_audit_engagement` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Writing the aggregation script that executes upon state change to 'Closed'._
*   **WHEN** the action is triggered: _the engagement rating is calculated at closure: 0 critical issues = "satisfactory", 1-3 = "needs improvement", >3 = "unsatisfactory"._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `sarah.miller.b4e183` (Lead Auditor) | 1. Navigate to **Audit > Engagements**.<br>2. Open an Advanced Audit Engagement and locate the `sn_audit_engagement` related list.<br>3. Execute the action: the engagement rating is calculated at closure: 0 critical issues = "satisfactory", 1-3 = "needs improvement", >3 = "unsatisfactory".. | The automation fires perfectly and the records on `sn_audit_engagement` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `sarah.miller.b4e183` (Lead Auditor) | 1. Modify the Audit Task, Milestone, or Observation to match the edge case: _Writing the aggregation script that executes upon state change to 'Closed'._.<br>2. Trigger the state transition or update.<br>3. Verify the Audit scope/budget/status updates correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_audit_engagement`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Audit Engagement Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-audit/concept/audit-management-overview.html)
