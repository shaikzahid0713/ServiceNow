---
Story: STRY001045
Feature: F-045
State: ⚪ To Do
Sprint: Sprint 2
Story Points: 5
Assignee: Developer
---

# STRY001045:  Control Attestation Delegation Constraints

🔗 **Related Feature:** [F-045](../../Features/F_045__Control_Attestation_Delegation_Constraints.md)

## 📖 User Story
**As a** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`),
**I want** prevent managers from delegating attestations "downward" to their direct reports. delegation is only allowed laterally or upward.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sys_user_delegate` (intercepted for GRC tasks)` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Writing a glide query to validate the managerial hierarchy tree on insert._
*   **WHEN** the action is triggered: _prevent managers from delegating attestations "downward" to their direct reports. delegation is only allowed laterally or upward._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `david.lopez.ee02c9` (Compliance Manager) | 1. Navigate to **Policy and Compliance > Controls**.<br>2. Open a Draft Control on `sys_user_delegate` (intercepted for GRC tasks)`.<br>3. Execute the action: prevent managers from delegating attestations "downward" to their direct reports. delegation is only allowed laterally or upward.. | The automation fires perfectly and the records on `sys_user_delegate` (intercepted for GRC tasks)` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `david.lopez.ee02c9` (Compliance Manager) | 1. Simulate the edge case: _Writing a glide query to validate the managerial hierarchy tree on insert._ (e.g., via Exception request or Attestation submission).<br>2. Verify the Compliance Score rolls up correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sys_user_delegate` (intercepted for GRC tasks)`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [User Administration Docs](https://docs.servicenow.com/bundle/vancouver-platform-administration/page/administer/users-and-groups/concept/c_Users.html)
