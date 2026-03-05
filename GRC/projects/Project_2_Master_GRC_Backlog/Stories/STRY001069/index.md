---
Story: STRY001069
Feature: F-069
State: ⚪ To Do
Sprint: Sprint 3
Story Points: 5
Assignee: Developer
---

# STRY001069:  Automated Risk Retirement on Control Deactivation

🔗 **Related Feature:** [F-069](../../Features/F_069__Automated_Risk_Retirement_on_Control_Deactivation.md)

## 📖 User Story
**As a** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`),
**I want** if all controls mitigating a specific risk are retired, flag the risk as "unmitigated" and block retirement until a new control is proposed.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_risk_m2m_risk_control` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Validating M2M relationships before allowing state changes._
*   **WHEN** the action is triggered: _if all controls mitigating a specific risk are retired, flag the risk as "unmitigated" and block retirement until a new control is proposed._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `mary.jackson.df569c` (Risk Manager) | 1. Navigate to the `sn_risk_m2m_risk_control` list view.<br>2. Select a target record.<br>3. Execute the action: if all controls mitigating a specific risk are retired, flag the risk as "unmitigated" and block retirement until a new control is proposed.. | The automation fires perfectly and the records on `sn_risk_m2m_risk_control` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `mary.jackson.df569c` (Risk Manager) | 1. Trigger the condition: _Validating M2M relationships before allowing state changes._.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_risk_m2m_risk_control`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [ServiceNow Developer API Reference](https://developer.servicenow.com/dev.do#!/reference)
