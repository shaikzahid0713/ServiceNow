---
Story: STRY001042
Feature: F-042
State: ⚪ To Do
Sprint: Sprint 2
Story Points: 5
Assignee: Developer
---

# STRY001042:  Policy Acknowledgment Escalation to Manager

🔗 **Related Feature:** [F-042](../../Features/F_042__Policy_Acknowledgment_Escalation_to_Manager.md)

## 📖 User Story
**As a** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`),
**I want** if an employee does not acknowledge a new policy within 14 days, auto-assign the acknowledgment task to their manager.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_compliance_policy_acknowledgement` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Reassigning assessment tasks requires modifying the underlying `asmt_
*   **WHEN** the action is triggered: _if an employee does not acknowledge a new policy within 14 days, auto-assign the acknowledgment task to their manager._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `david.lopez.ee02c9` (Compliance Manager) | 1. Navigate to **Policy and Compliance > Controls**.<br>2. Open a Draft Control on `sn_compliance_policy_acknowledgement`.<br>3. Execute the action: if an employee does not acknowledge a new policy within 14 days, auto-assign the acknowledgment task to their manager.. | The automation fires perfectly and the records on `sn_compliance_policy_acknowledgement` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `david.lopez.ee02c9` (Compliance Manager) | 1. Simulate the edge case: _Reassigning assessment tasks requires modifying the underlying `asmt_ (e.g., via Exception request or Attestation submission).<br>2. Verify the Compliance Score rolls up correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_compliance_policy_acknowledgement`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Policy Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/concept/policy-management-overview.html)
