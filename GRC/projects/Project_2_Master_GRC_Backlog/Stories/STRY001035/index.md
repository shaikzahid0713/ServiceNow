---
Story: STRY001035
Feature: F-035
State: ⚪ To Do
Sprint: Sprint 2
Story Points: 5
Assignee: Developer
---

# STRY001035:  Continuous Monitoring Pre fetch Validator

🔗 **Related Feature:** [F-035](../../Features/F_035__Continuous_Monitoring_Pre_fetch_Validator.md)

## 📖 User Story
**As a** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`),
**I want** before a scheduled indicator runs against an employee control, check if the employee's `sys_user` account is locked. if locked, skip the indicator execution to prevent false positives.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_comp_indicator` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Modifying the OOB Indicator Engine execution script._
*   **WHEN** the action is triggered: _before a scheduled indicator runs against an employee control, check if the employee's `sys_user` account is locked. if locked, skip the indicator execution to prevent false positives._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `david.lopez.ee02c9` (Compliance Manager) | 1. Navigate to **Policy and Compliance > Controls**.<br>2. Open a Draft Control on `sn_comp_indicator`.<br>3. Execute the action: before a scheduled indicator runs against an employee control, check if the employee's `sys_user` account is locked. if locked, skip the indicator execution to prevent false positives.. | The automation fires perfectly and the records on `sn_comp_indicator` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `david.lopez.ee02c9` (Compliance Manager) | 1. Simulate the edge case: _Modifying the OOB Indicator Engine execution script._ (e.g., via Exception request or Attestation submission).<br>2. Verify the Compliance Score rolls up correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_comp_indicator`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [User Administration Docs](https://docs.servicenow.com/bundle/vancouver-platform-administration/page/administer/users-and-groups/concept/c_Users.html)
