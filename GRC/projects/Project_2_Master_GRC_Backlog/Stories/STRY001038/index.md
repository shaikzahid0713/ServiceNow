---
Story: STRY001038
Feature: F-038
State: ⚪ To Do
Sprint: Sprint 2
Story Points: 5
Assignee: Developer
---

# STRY001038:  Mandatory Control Re baselining after Issue Closure

🔗 **Related Feature:** [F-038](../../Features/F_038__Mandatory_Control_Re_baselining_after_Issue_Closure.md)

## 📖 User Story
**As a** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`),
**I want** when an issue against a control is closed, force the control into the "attest" state immediately, bypassing the normal frequency schedule.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_grc_issue` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Triggering state flows programmatically using the OOB GRC API._
*   **WHEN** the action is triggered: _when an issue against a control is closed, force the control into the "attest" state immediately, bypassing the normal frequency schedule._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `david.lopez.ee02c9` (Compliance Manager) | 1. Navigate to **Policy and Compliance > Controls**.<br>2. Open a Draft Control on `sn_grc_issue`.<br>3. Execute the action: when an issue against a control is closed, force the control into the "attest" state immediately, bypassing the normal frequency schedule.. | The automation fires perfectly and the records on `sn_grc_issue` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `david.lopez.ee02c9` (Compliance Manager) | 1. Simulate the edge case: _Triggering state flows programmatically using the OOB GRC API._ (e.g., via Exception request or Attestation submission).<br>2. Verify the Compliance Score rolls up correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_grc_issue`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [GRC Issues Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/concept/c_Issues.html)
* [Compliance Controls Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/concept/c_Controls.html)
