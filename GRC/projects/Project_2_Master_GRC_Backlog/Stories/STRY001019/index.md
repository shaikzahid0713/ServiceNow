---
Story: STRY001019
Feature: F-019
State: ⚪ To Do
Sprint: Sprint 1
Story Points: 5
Assignee: Developer
---

# STRY001019:  Automated Entity Owner Delegation during PTO

🔗 **Related Feature:** [F-019](../../Features/F_019__Automated_Entity_Owner_Delegation_during_PTO.md)

## 📖 User Story
**As a** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`),
**I want** if an employee marks themselves as out of office in the core platform, temporarily route all grc approvals/attestations to their delegate.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sys_user_delegate` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Intercepting the baseline GRC approval routing logic dynamically._
*   **WHEN** the action is triggered: _if an employee marks themselves as out of office in the core platform, temporarily route all grc approvals/attestations to their delegate._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Navigate to the `sys_user_delegate` list view.<br>2. Select a target record.<br>3. Execute the action: if an employee marks themselves as out of office in the core platform, temporarily route all grc approvals/attestations to their delegate.. | The automation fires perfectly and the records on `sys_user_delegate` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Trigger the condition: _Intercepting the baseline GRC approval routing logic dynamically._.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sys_user_delegate`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [User Administration Docs](https://docs.servicenow.com/bundle/vancouver-platform-administration/page/administer/users-and-groups/concept/c_Users.html)
* [Entity Scoping Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-common/concept/entity-scoping.html)
