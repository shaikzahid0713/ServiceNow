---
Story: STRY001087
Feature: F-087
State: ⚪ To Do
Sprint: Sprint 4
Story Points: 5
Assignee: Developer
---

# STRY001087:  Walkthrough Script Version Controller

🔗 **Related Feature:** [F-087](../../Features/F_087__Walkthrough_Script_Version_Controller.md)

## 📖 User Story
**As a** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`),
**I want** attach a standard "walkthrough questionnaire" to a task. if the template is updated mid-audit, do not update existing in-flight tasks.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_audit_task` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Deep copying data instead of using reference fields to prevent dynamic updates._
*   **WHEN** the action is triggered: _attach a standard "walkthrough questionnaire" to a task. if the template is updated mid-audit, do not update existing in-flight tasks._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `sarah.miller.b4e183` (Lead Auditor) | 1. Navigate to **Audit > Engagements**.<br>2. Open an Advanced Audit Engagement and locate the `sn_audit_task` related list.<br>3. Execute the action: attach a standard "walkthrough questionnaire" to a task. if the template is updated mid-audit, do not update existing in-flight tasks.. | The automation fires perfectly and the records on `sn_audit_task` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `sarah.miller.b4e183` (Lead Auditor) | 1. Modify the Audit Task, Milestone, or Observation to match the edge case: _Deep copying data instead of using reference fields to prevent dynamic updates._.<br>2. Trigger the state transition or update.<br>3. Verify the Audit scope/budget/status updates correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_audit_task`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [ServiceNow Developer API Reference](https://developer.servicenow.com/dev.do#!/reference)
