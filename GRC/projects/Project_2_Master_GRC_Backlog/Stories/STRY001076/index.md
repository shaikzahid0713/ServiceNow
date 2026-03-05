---
Story: STRY001076
Feature: F-076
State: ⚪ To Do
Sprint: Sprint 4
Story Points: 5
Assignee: Developer
---

# STRY001076:  Audit Engagement Budget vs Actual Burn Rate Alerter

🔗 **Related Feature:** [F-076](../../Features/F_076__Audit_Engagement_Budget_vs_Actual_Burn_Rate_Alerter.md)

## 📖 User Story
**As a** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`),
**I want** if the sum of time card hours * auditor hourly rate exceeds the engagement budget before the fieldwork phase is 50% complete, send an alert.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `time_card` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Calculating burn rates dynamically using financial rollups._
*   **WHEN** the action is triggered: _if the sum of time card hours * auditor hourly rate exceeds the engagement budget before the fieldwork phase is 50% complete, send an alert._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `sarah.miller.b4e183` (Lead Auditor) | 1. Navigate to **Audit > Engagements**.<br>2. Open an Advanced Audit Engagement and locate the `time_card` related list.<br>3. Execute the action: if the sum of time card hours * auditor hourly rate exceeds the engagement budget before the fieldwork phase is 50% complete, send an alert.. | The automation fires perfectly and the records on `time_card` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `sarah.miller.b4e183` (Lead Auditor) | 1. Modify the Audit Task, Milestone, or Observation to match the edge case: _Calculating burn rates dynamically using financial rollups._.<br>2. Trigger the state transition or update.<br>3. Verify the Audit scope/budget/status updates correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `time_card`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Audit Engagement Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-audit/concept/audit-management-overview.html)
