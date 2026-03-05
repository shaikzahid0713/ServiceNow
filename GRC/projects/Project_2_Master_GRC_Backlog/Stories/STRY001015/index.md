---
Story: STRY001015
Feature: F-015
State: ⚪ To Do
Sprint: Sprint 1
Story Points: 5
Assignee: Developer
---

# STRY001015:  Board Member Entity Segregation   ACL Shielding

🔗 **Related Feature:** [F-015](../../Features/F_015__Board_Member_Entity_Segregation___ACL_Shielding.md)

## 📖 User Story
**As a** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`),
**I want** entities classified as "board members" can only be viewed by the `grc_executive` role. hide them from standard `grc_user` roles.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_grc_profile` (ACLs)` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Ensuring Item Generation scripts running as 'System' can still read and process these restricted entities._
*   **WHEN** the action is triggered: _entities classified as "board members" can only be viewed by the `grc_executive` role. hide them from standard `grc_user` roles._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Navigate to the `sn_grc_profile` (ACLs)` list view.<br>2. Select a target record.<br>3. Execute the action: entities classified as "board members" can only be viewed by the `grc_executive` role. hide them from standard `grc_user` roles.. | The automation fires perfectly and the records on `sn_grc_profile` (ACLs)` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Trigger the condition: _Ensuring Item Generation scripts running as 'System' can still read and process these restricted entities._.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_grc_profile` (ACLs)`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Entity Scoping Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-common/concept/entity-scoping.html)
