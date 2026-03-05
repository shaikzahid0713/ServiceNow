---
Story: STRY001007
Feature: F-007
State: ⚪ To Do
Sprint: Sprint 1
Story Points: 5
Assignee: Developer
---

# STRY001007:  Orphaned Entity Sweeper

🔗 **Related Feature:** [F-007](../../Features/F_007__Orphaned_Entity_Sweeper.md)

## 📖 User Story
**As a** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`),
**I want** detect entities that have no related controls, risks, or engagements for >365 days and auto-archive them to save database space.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_grc_profile` and all related M2M tables.` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Using GlideAggregate to efficiently identify zero-relationship records across millions of rows._
*   **WHEN** the action is triggered: _detect entities that have no related controls, risks, or engagements for >365 days and auto-archive them to save database space._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Navigate to the `sn_grc_profile` and all related M2M tables.` list view.<br>2. Select a target record.<br>3. Execute the action: detect entities that have no related controls, risks, or engagements for >365 days and auto-archive them to save database space.. | The automation fires perfectly and the records on `sn_grc_profile` and all related M2M tables.` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Trigger the condition: _Using GlideAggregate to efficiently identify zero-relationship records across millions of rows._.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_grc_profile` and all related M2M tables.`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Entity Scoping Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-common/concept/entity-scoping.html)
