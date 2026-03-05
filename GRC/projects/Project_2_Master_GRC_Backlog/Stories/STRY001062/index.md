---
Story: STRY001062
Feature: F-062
State: ⚪ To Do
Sprint: Sprint 3
Story Points: 5
Assignee: Developer
---

# STRY001062:  Cross Departmental Risk Contagion Alerts

🔗 **Related Feature:** [F-062](../../Features/F_062__Cross_Departmental_Risk_Contagion_Alerts.md)

## 📖 User Story
**As a** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`),
**I want** if it risk goes critical, send a warning to hr risk owners, as system outages affect payroll.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_risk_risk` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Graph mapping business service relationships and traversing them via script._
*   **WHEN** the action is triggered: _if it risk goes critical, send a warning to hr risk owners, as system outages affect payroll._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `mary.jackson.df569c` (Risk Manager) | 1. Navigate to the `sn_risk_risk` list view.<br>2. Select a target record.<br>3. Execute the action: if it risk goes critical, send a warning to hr risk owners, as system outages affect payroll.. | The automation fires perfectly and the records on `sn_risk_risk` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `mary.jackson.df569c` (Risk Manager) | 1. Trigger the condition: _Graph mapping business service relationships and traversing them via script._.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_risk_risk`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Risk Register Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-risk/concept/risk-register.html)
