---
Story: STRY001033
Feature: F-033
State: ⚪ To Do
Sprint: Sprint 2
Story Points: 5
Assignee: Developer
---

# STRY001033:  Control Objective Exclusivity Rules

🔗 **Related Feature:** [F-033](../../Features/F_033__Control_Objective_Exclusivity_Rules.md)

## 📖 User Story
**As a** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`),
**I want** ensure an employee entity is never assigned two mutually exclusive control objectives (e.g., "must use windows" and "must use mac").,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_compliance_control` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Creating a custom M2M table for "Mutually Exclusive Objectives" and writing an abort Business Rule on Control generation._
*   **WHEN** the action is triggered: _ensure an employee entity is never assigned two mutually exclusive control objectives (e.g., "must use windows" and "must use mac")._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `david.lopez.ee02c9` (Compliance Manager) | 1. Navigate to **Policy and Compliance > Controls**.<br>2. Open a Draft Control on `sn_compliance_control`.<br>3. Execute the action: ensure an employee entity is never assigned two mutually exclusive control objectives (e.g., "must use windows" and "must use mac").. | The automation fires perfectly and the records on `sn_compliance_control` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `david.lopez.ee02c9` (Compliance Manager) | 1. Simulate the edge case: _Creating a custom M2M table for "Mutually Exclusive Objectives" and writing an abort Business Rule on Control generation._ (e.g., via Exception request or Attestation submission).<br>2. Verify the Compliance Score rolls up correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_compliance_control`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Compliance Controls Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/concept/c_Controls.html)
