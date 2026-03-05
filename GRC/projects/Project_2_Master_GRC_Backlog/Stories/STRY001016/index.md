---
Story: STRY001016
Feature: F-016
State: ⚪ To Do
Sprint: Sprint 1
Story Points: 5
Assignee: Developer
---

# STRY001016:  Daily Entity Churn Metric Collector

🔗 **Related Feature:** [F-016](../../Features/F_016__Daily_Entity_Churn_Metric_Collector.md)

## 📖 User Story
**As a** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`),
**I want** create a custom metric that logs how many entities were created, retired, or updated each day for dashboard trending.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `metric_definition` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Writing a scheduled job to aggregate this data daily without bogging down the system._
*   **WHEN** the action is triggered: _create a custom metric that logs how many entities were created, retired, or updated each day for dashboard trending._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Navigate to the `metric_definition` list view.<br>2. Select a target record.<br>3. Execute the action: create a custom metric that logs how many entities were created, retired, or updated each day for dashboard trending.. | The automation fires perfectly and the records on `metric_definition` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Trigger the condition: _Writing a scheduled job to aggregate this data daily without bogging down the system._.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `metric_definition`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [ServiceNow Developer API Reference](https://developer.servicenow.com/dev.do#!/reference)
