---
Story: STRY001049
Feature: F-049
State: ⚪ To Do
Sprint: Sprint 2
Story Points: 5
Assignee: Developer
---

# STRY001049:  Multi Regulatory Control Mapping Normalizer

🔗 **Related Feature:** [F-049](../../Features/F_049__Multi_Regulatory_Control_Mapping_Normalizer.md)

## 📖 User Story
**As a** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`),
**I want** if a single control satisfies hipaa, soc2, and iso, the attestation ui must display exactly which regulations this satisfies to the user.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_compliance_control` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Querying deep M2M relationships and passing them to a UI page/Client Script._
*   **WHEN** the action is triggered: _if a single control satisfies hipaa, soc2, and iso, the attestation ui must display exactly which regulations this satisfies to the user._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `david.lopez.ee02c9` (Compliance Manager) | 1. Navigate to **Policy and Compliance > Controls**.<br>2. Open a Draft Control on `sn_compliance_control`.<br>3. Execute the action: if a single control satisfies hipaa, soc2, and iso, the attestation ui must display exactly which regulations this satisfies to the user.. | The automation fires perfectly and the records on `sn_compliance_control` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `david.lopez.ee02c9` (Compliance Manager) | 1. Simulate the edge case: _Querying deep M2M relationships and passing them to a UI page/Client Script._ (e.g., via Exception request or Attestation submission).<br>2. Verify the Compliance Score rolls up correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_compliance_control`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Compliance Controls Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/concept/c_Controls.html)
