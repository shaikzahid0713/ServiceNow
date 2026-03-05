---
Story: STRY001011
Feature: F-011
State: ⚪ To Do
Sprint: Sprint 1
Story Points: 5
Assignee: Developer
---

# STRY001011:  Rehire Entity Reactivation   History Stitching

🔗 **Related Feature:** [F-011](../../Features/F_011__Rehire_Entity_Reactivation___History_Stitching.md)

## 📖 User Story
**As a** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`),
**I want** when a user is rehired (new `sys_user` record but same employee id), find their old retired entity, reactivate it, and remap it to the new `sys_user` to preserve historical audit data.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_grc_profile` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Bypassing the OOB restriction that strictly binds an Entity to a specific `sys_
*   **WHEN** the action is triggered: _when a user is rehired (new `sys_user` record but same employee id), find their old retired entity, reactivate it, and remap it to the new `sys_user` to preserve historical audit data._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Navigate to the `sn_grc_profile` list view.<br>2. Select a target record.<br>3. Execute the action: when a user is rehired (new `sys_user` record but same employee id), find their old retired entity, reactivate it, and remap it to the new `sys_user` to preserve historical audit data.. | The automation fires perfectly and the records on `sn_grc_profile` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Trigger the condition: _Bypassing the OOB restriction that strictly binds an Entity to a specific `sys_.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_grc_profile`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [User Administration Docs](https://docs.servicenow.com/bundle/vancouver-platform-administration/page/administer/users-and-groups/concept/c_Users.html)
* [Entity Scoping Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-common/concept/entity-scoping.html)
