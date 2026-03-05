---
Story: STRY001006
Feature: F-006
State: ⚪ To Do
Sprint: Sprint 1
Story Points: 5
Assignee: Developer
---

# STRY001006:   Toxic Combination  Role Assessor on Entity Creation

🔗 **Related Feature:** [F-006](../../Features/F_006___Toxic_Combination__Role_Assessor_on_Entity_Creation.md)

## 📖 User Story
**As a** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`),
**I want** if an employee entity is created, evaluate their servicenow roles. if they hold both `user_admin` and `grc_admin`, flag the entity with a "segregation of duties (sod) violation" custom field.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_grc_profile` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Efficiently querying user roles without heavily taxing the platform during mass Item Generation._
*   **WHEN** the action is triggered: _if an employee entity is created, evaluate their servicenow roles. if they hold both `user_admin` and `grc_admin`, flag the entity with a "segregation of duties (sod) violation" custom field._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Navigate to the `sn_grc_profile` list view.<br>2. Select a target record.<br>3. Execute the action: if an employee entity is created, evaluate their servicenow roles. if they hold both `user_admin` and `grc_admin`, flag the entity with a "segregation of duties (sod) violation" custom field.. | The automation fires perfectly and the records on `sn_grc_profile` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Trigger the condition: _Efficiently querying user roles without heavily taxing the platform during mass Item Generation._.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_grc_profile`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [User Administration Docs](https://docs.servicenow.com/bundle/vancouver-platform-administration/page/administer/users-and-groups/concept/c_Users.html)
* [Entity Scoping Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-common/concept/entity-scoping.html)
