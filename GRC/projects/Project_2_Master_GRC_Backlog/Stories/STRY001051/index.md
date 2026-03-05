---
Story: STRY001051
Feature: F-051
State: ⚪ To Do
Sprint: Sprint 3
Story Points: 5
Assignee: Developer
---

# STRY001051:  Contagion Risk Score Multiplier

🔗 **Related Feature:** [F-051](../../Features/F_051__Contagion_Risk_Score_Multiplier.md)

## 📖 User Story
**As a** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`),
**I want** if 3 or more employees in the same department have a "high" risk for "phishing", automatically apply a 1.5x "contagion multiplier" to the overall department entity risk score.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_risk_risk` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Building custom RAM script includes to look at sibling Entities during calculation._
*   **WHEN** the action is triggered: _if 3 or more employees in the same department have a "high" risk for "phishing", automatically apply a 1.5x "contagion multiplier" to the overall department entity risk score._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `mary.jackson.df569c` (Risk Manager) | 1. Navigate to **Advanced Risk Assessment > Risk Assessments** or **Risk Events**.<br>2. Open a standard record on `sn_risk_risk`.<br>3. Execute the action: if 3 or more employees in the same department have a "high" risk for "phishing", automatically apply a 1.5x "contagion multiplier" to the overall department entity risk score.. | The automation fires perfectly and the records on `sn_risk_risk` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `mary.jackson.df569c` (Risk Manager) | 1. Trigger the RAM calculation or Risk Event creation.<br>2. Ensure the condition occurs: _Building custom RAM script includes to look at sibling Entities during calculation._.<br>3. Verify the Risk Engine processes the score correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_risk_risk`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Risk Register Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-risk/concept/risk-register.html)
* [Advanced Risk Assessment Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-risk/concept/advanced-risk-assessment.html)
