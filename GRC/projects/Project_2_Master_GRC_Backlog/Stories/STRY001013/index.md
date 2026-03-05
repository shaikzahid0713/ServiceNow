---
Story: STRY001013
Feature: F-013
State: ⚪ To Do
Sprint: Sprint 1
Story Points: 5
Assignee: Developer
---

# STRY001013:  Bulk Entity Reassignment Safeguard limits

🔗 **Related Feature:** [F-013](../../Features/F_013__Bulk_Entity_Reassignment_Safeguard_limits.md)

## 📖 User Story
**As a** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`),
**I want** prevent any user from updating the "owner" of more than 50 entities at once via list edit to prevent accidental mass-reassignments.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_grc_profile` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Implementing an `onCellEdit` client script paired with an `onBefore` Business Rule counter._
*   **WHEN** the action is triggered: _prevent any user from updating the "owner" of more than 50 entities at once via list edit to prevent accidental mass-reassignments._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Navigate to the `sn_grc_profile` list view.<br>2. Select a target record.<br>3. Execute the action: prevent any user from updating the "owner" of more than 50 entities at once via list edit to prevent accidental mass-reassignments.. | The automation fires perfectly and the records on `sn_grc_profile` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Trigger the condition: _Implementing an `onCellEdit` client script paired with an `onBefore` Business Rule counter._.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_grc_profile`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Entity Scoping Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-common/concept/entity-scoping.html)
