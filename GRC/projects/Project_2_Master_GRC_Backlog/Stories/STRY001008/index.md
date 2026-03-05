---
Story: STRY001008
Feature: F-008
State: ⚪ To Do
Sprint: Sprint 1
Story Points: 5
Assignee: Developer
---

# STRY001008:  Managerial Hierarchy Sync for Entity Classes

🔗 **Related Feature:** [F-008](../../Features/F_008__Managerial_Hierarchy_Sync_for_Entity_Classes.md)

## 📖 User Story
**As a** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`),
**I want** if a user is promoted to a "manager" (i.e., they appear in someone else's `manager` field), auto-promote their entity class from "employee" to "management".,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sys_user` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Ensuring the cascading class rule doesn't conflict with existing manual class overrides._
*   **WHEN** the action is triggered: _if a user is promoted to a "manager" (i.e., they appear in someone else's `manager` field), auto-promote their entity class from "employee" to "management"._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Navigate to the `sys_user` list view.<br>2. Select a target record.<br>3. Execute the action: if a user is promoted to a "manager" (i.e., they appear in someone else's `manager` field), auto-promote their entity class from "employee" to "management".. | The automation fires perfectly and the records on `sys_user` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Trigger the condition: _Ensuring the cascading class rule doesn't conflict with existing manual class overrides._.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sys_user`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [User Administration Docs](https://docs.servicenow.com/bundle/vancouver-platform-administration/page/administer/users-and-groups/concept/c_Users.html)
* [Entity Scoping Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-common/concept/entity-scoping.html)
