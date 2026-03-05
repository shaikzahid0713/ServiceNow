---
Story: STRY001047
Feature: F-047
State: ⚪ To Do
Sprint: Sprint 2
Story Points: 5
Assignee: Developer
---

# STRY001047:  Evidence Tampering Detector

🔗 **Related Feature:** [F-047](../../Features/F_047__Evidence_Tampering_Detector.md)

## 📖 User Story
**As a** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`),
**I want** calculate an md5 hash of attachments uploaded as evidence. if the same hash was uploaded for a previous year's attestation, flag it as "duplicate evidence".,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sys_attachment` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Interacting with the `GlideDigest` API on binary attachment data._
*   **WHEN** the action is triggered: _calculate an md5 hash of attachments uploaded as evidence. if the same hash was uploaded for a previous year's attestation, flag it as "duplicate evidence"._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `david.lopez.ee02c9` (Compliance Manager) | 1. Navigate to **Policy and Compliance > Controls**.<br>2. Open a Draft Control on `sys_attachment`.<br>3. Execute the action: calculate an md5 hash of attachments uploaded as evidence. if the same hash was uploaded for a previous year's attestation, flag it as "duplicate evidence".. | The automation fires perfectly and the records on `sys_attachment` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `david.lopez.ee02c9` (Compliance Manager) | 1. Simulate the edge case: _Interacting with the `GlideDigest` API on binary attachment data._ (e.g., via Exception request or Attestation submission).<br>2. Verify the Compliance Score rolls up correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sys_attachment`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Compliance Controls Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/concept/c_Controls.html)
