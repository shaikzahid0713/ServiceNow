---
Story: STRY001053
Feature: F-053
State: ⚪ To Do
Sprint: Sprint 3
Story Points: 5
Assignee: Developer
---

# STRY001053:  RAM Methodology Drift Detector

🔗 **Related Feature:** [F-053](../../Features/F_053__RAM_Methodology_Drift_Detector.md)

## 📖 User Story
**As a** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`),
**I want** if a ram configuration is modified, identify all existing risk assessments evaluated under the old version and flag them with a ui indicator: "calculated with deprecated methodology.",
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_risk_advanced_ram` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Version tracking for methodologies which isn't natively robust in OOB._
*   **WHEN** the action is triggered: _if a ram configuration is modified, identify all existing risk assessments evaluated under the old version and flag them with a ui indicator: "calculated with deprecated methodology."_
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `mary.jackson.df569c` (Risk Manager) | 1. Navigate to **Advanced Risk Assessment > Risk Assessments** or **Risk Events**.<br>2. Open a standard record on `sn_risk_advanced_ram`.<br>3. Execute the action: if a ram configuration is modified, identify all existing risk assessments evaluated under the old version and flag them with a ui indicator: "calculated with deprecated methodology.". | The automation fires perfectly and the records on `sn_risk_advanced_ram` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `mary.jackson.df569c` (Risk Manager) | 1. Trigger the RAM calculation or Risk Event creation.<br>2. Ensure the condition occurs: _Version tracking for methodologies which isn't natively robust in OOB._.<br>3. Verify the Risk Engine processes the score correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_risk_advanced_ram`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Advanced Risk Assessment Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-risk/concept/advanced-risk-assessment.html)
