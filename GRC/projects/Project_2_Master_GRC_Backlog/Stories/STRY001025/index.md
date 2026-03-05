---
Story: STRY001025
Feature: F-025
State: ⚪ To Do
Sprint: Sprint 1
Story Points: 5
Assignee: Developer
---

# STRY001025:  Self Service Entity Profiling

🔗 **Related Feature:** [F-025](../../Features/F_025__Self_Service_Entity_Profiling.md)

## 📖 User Story
**As a** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`),
**I want** allow employees to fill out a catalog item that dynamically updates their entity's criticality based on their self-reported access to sensitive systems.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sc_req_item` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Parsing variable payloads in a Flow to update the GRC Profile securely._
*   **WHEN** the action is triggered: _allow employees to fill out a catalog item that dynamically updates their entity's criticality based on their self-reported access to sensitive systems._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Navigate to the `sc_req_item` list view.<br>2. Select a target record.<br>3. Execute the action: allow employees to fill out a catalog item that dynamically updates their entity's criticality based on their self-reported access to sensitive systems.. | The automation fires perfectly and the records on `sc_req_item` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Trigger the condition: _Parsing variable payloads in a Flow to update the GRC Profile securely._.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sc_req_item`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Entity Scoping Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-common/concept/entity-scoping.html)
