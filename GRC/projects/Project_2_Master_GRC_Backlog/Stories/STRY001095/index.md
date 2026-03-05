---
Story: STRY001095
Feature: F-095
State: ⚪ To Do
Sprint: Sprint 4
Story Points: 5
Assignee: Developer
---

# STRY001095:  Audit Plan Carry over Logic

🔗 **Related Feature:** [F-095](../../Features/F_095__Audit_Plan_Carry_over_Logic.md)

## 📖 User Story
**As a** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`),
**I want** if an audit plan ends the year with engagements still in "draft", auto-clone those engagements into the next year's audit plan.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_audit_plan` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Deep cloning related records (scope, tasks) using GlideRecord._
*   **WHEN** the action is triggered: _if an audit plan ends the year with engagements still in "draft", auto-clone those engagements into the next year's audit plan._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `sarah.miller.b4e183` (Lead Auditor) | 1. Navigate to **Audit > Engagements**.<br>2. Open an Advanced Audit Engagement and locate the `sn_audit_plan` related list.<br>3. Execute the action: if an audit plan ends the year with engagements still in "draft", auto-clone those engagements into the next year's audit plan.. | The automation fires perfectly and the records on `sn_audit_plan` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `sarah.miller.b4e183` (Lead Auditor) | 1. Modify the Audit Task, Milestone, or Observation to match the edge case: _Deep cloning related records (scope, tasks) using GlideRecord._.<br>2. Trigger the state transition or update.<br>3. Verify the Audit scope/budget/status updates correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_audit_plan`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Audit Engagement Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-audit/concept/audit-management-overview.html)
