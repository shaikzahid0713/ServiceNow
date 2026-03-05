---
Story: STRY001090
Feature: F-090
State: ⚪ To Do
Sprint: Sprint 4
Story Points: 5
Assignee: Developer
---

# STRY001090:  Engagement Scope Creep Detector

🔗 **Related Feature:** [F-090](../../Features/F_090__Engagement_Scope_Creep_Detector.md)

## 📖 User Story
**As a** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`),
**I want** if >10 entities are added to the engagement scope *after* the "fieldwork" state has started, require lead auditor approval via a generated approval record.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_audit_m2m_engagement_profile` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Detecting scope additions based on the parent Engagement's state._
*   **WHEN** the action is triggered: _if >10 entities are added to the engagement scope *after* the "fieldwork" state has started, require lead auditor approval via a generated approval record._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `sarah.miller.b4e183` (Lead Auditor) | 1. Navigate to **Audit > Engagements**.<br>2. Open an Advanced Audit Engagement and locate the `sn_audit_m2m_engagement_profile` related list.<br>3. Execute the action: if >10 entities are added to the engagement scope *after* the "fieldwork" state has started, require lead auditor approval via a generated approval record.. | The automation fires perfectly and the records on `sn_audit_m2m_engagement_profile` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `sarah.miller.b4e183` (Lead Auditor) | 1. Modify the Audit Task, Milestone, or Observation to match the edge case: _Detecting scope additions based on the parent Engagement's state._.<br>2. Trigger the state transition or update.<br>3. Verify the Audit scope/budget/status updates correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_audit_m2m_engagement_profile`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [ServiceNow Developer API Reference](https://developer.servicenow.com/dev.do#!/reference)
