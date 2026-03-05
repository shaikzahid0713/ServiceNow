---
Story: STRY001027
Feature: F-027
State: ⚪ To Do
Sprint: Sprint 2
Story Points: 5
Assignee: Developer
---

# STRY001027:  Attestation Fatigue Preventer

🔗 **Related Feature:** [F-027](../../Features/F_027__Attestation_Fatigue_Preventer.md)

## 📖 User Story
**As a** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`),
**I want** if an employee receives more than 5 control attestations in a week, bundle them into a single custom task, suspending the individual attestations until the bundle is complete.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `asmt_assessment_instance` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Intercepting the baseline Assessment engine before it sends the emails._
*   **WHEN** the action is triggered: _if an employee receives more than 5 control attestations in a week, bundle them into a single custom task, suspending the individual attestations until the bundle is complete._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `david.lopez.ee02c9` (Compliance Manager) | 1. Navigate to **Policy and Compliance > Controls**.<br>2. Open a Draft Control on `asmt_assessment_instance`.<br>3. Execute the action: if an employee receives more than 5 control attestations in a week, bundle them into a single custom task, suspending the individual attestations until the bundle is complete.. | The automation fires perfectly and the records on `asmt_assessment_instance` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `david.lopez.ee02c9` (Compliance Manager) | 1. Simulate the edge case: _Intercepting the baseline Assessment engine before it sends the emails._ (e.g., via Exception request or Attestation submission).<br>2. Verify the Compliance Score rolls up correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `asmt_assessment_instance`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Compliance Controls Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/concept/c_Controls.html)
