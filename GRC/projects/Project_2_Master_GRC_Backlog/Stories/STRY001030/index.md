---
Story: STRY001030
Feature: F-030
State: ⚪ To Do
Sprint: Sprint 2
Story Points: 5
Assignee: Developer
---

# STRY001030:  Policy Readability Score  Flesch Kincaid  Validator

🔗 **Related Feature:** [F-030](../../Features/F_030__Policy_Readability_Score__Flesch_Kincaid__Validator.md)

## 📖 User Story
**As a** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`),
**I want** on the policy form, an "analyze readability" ui action calculates the flesch-kincaid score of the description field. it prevents moving to "review" if the score is too complex for general employees.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_compliance_policy` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Writing the text-parsing algorithm in pure JavaScript (Regex/String manipulation)._
*   **WHEN** the action is triggered: _on the policy form, an "analyze readability" ui action calculates the flesch-kincaid score of the description field. it prevents moving to "review" if the score is too complex for general employees._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `david.lopez.ee02c9` (Compliance Manager) | 1. Navigate to **Policy and Compliance > Controls**.<br>2. Open a Draft Control on `sn_compliance_policy`.<br>3. Execute the action: on the policy form, an "analyze readability" ui action calculates the flesch-kincaid score of the description field. it prevents moving to "review" if the score is too complex for general employees.. | The automation fires perfectly and the records on `sn_compliance_policy` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `david.lopez.ee02c9` (Compliance Manager) | 1. Simulate the edge case: _Writing the text-parsing algorithm in pure JavaScript (Regex/String manipulation)._ (e.g., via Exception request or Attestation submission).<br>2. Verify the Compliance Score rolls up correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_compliance_policy`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Policy Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/concept/policy-management-overview.html)
