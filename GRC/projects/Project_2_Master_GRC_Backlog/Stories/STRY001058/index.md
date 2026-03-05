---
Story: STRY001058
Feature: F-058
State: ⚪ To Do
Sprint: Sprint 3
Story Points: 5
Assignee: Developer
---

# STRY001058:  Risk Event Near Miss Escalation Logic

🔗 **Related Feature:** [F-058](../../Features/F_058__Risk_Event_Near_Miss_Escalation_Logic.md)

## 📖 User Story
**As a** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`),
**I want** if a risk event is categorized as a "near miss", do not calculate financial loss, but trigger an automated audit observation.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_risk_advanced_risk_event` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Bridging the Advanced Risk and Advanced Audit modules programmatically._
*   **WHEN** the action is triggered: _if a risk event is categorized as a "near miss", do not calculate financial loss, but trigger an automated audit observation._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `mary.jackson.df569c` (Risk Manager) | 1. Navigate to **Advanced Risk Assessment > Risk Assessments** or **Risk Events**.<br>2. Open a standard record on `sn_risk_advanced_risk_event`.<br>3. Execute the action: if a risk event is categorized as a "near miss", do not calculate financial loss, but trigger an automated audit observation.. | The automation fires perfectly and the records on `sn_risk_advanced_risk_event` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `mary.jackson.df569c` (Risk Manager) | 1. Trigger the RAM calculation or Risk Event creation.<br>2. Ensure the condition occurs: _Bridging the Advanced Risk and Advanced Audit modules programmatically._.<br>3. Verify the Risk Engine processes the score correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_risk_advanced_risk_event`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Risk Events Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-risk/concept/risk-events-overview.html)
