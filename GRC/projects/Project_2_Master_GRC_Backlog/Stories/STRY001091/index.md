---
Story: STRY001091
Feature: F-091
State: ⚪ To Do
Sprint: Sprint 4
Story Points: 5
Assignee: Developer
---

# STRY001091:  Time Card Lock after Engagement Closure

🔗 **Related Feature:** [F-091](../../Features/F_091__Time_Card_Lock_after_Engagement_Closure.md)

## 📖 User Story
**As a** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`),
**I want** once an audit engagement moves to "closed", prevent any further time cards from being submitted against its tasks.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `time_card` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Data Policies crossing application scopes (Time Card vs Audit)._
*   **WHEN** the action is triggered: _once an audit engagement moves to "closed", prevent any further time cards from being submitted against its tasks._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `sarah.miller.b4e183` (Lead Auditor) | 1. Navigate to **Audit > Engagements**.<br>2. Open an Advanced Audit Engagement and locate the `time_card` related list.<br>3. Execute the action: once an audit engagement moves to "closed", prevent any further time cards from being submitted against its tasks.. | The automation fires perfectly and the records on `time_card` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `sarah.miller.b4e183` (Lead Auditor) | 1. Modify the Audit Task, Milestone, or Observation to match the edge case: _Data Policies crossing application scopes (Time Card vs Audit)._.<br>2. Trigger the state transition or update.<br>3. Verify the Audit scope/budget/status updates correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `time_card`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [ServiceNow Developer API Reference](https://developer.servicenow.com/dev.do#!/reference)
