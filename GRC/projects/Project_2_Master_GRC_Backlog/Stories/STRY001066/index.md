---
Story: STRY001066
Feature: F-066
State: ⚪ To Do
Sprint: Sprint 3
Story Points: 5
Assignee: Developer
---

# STRY001066:  Vendor Induced Employee Risk Tagging

🔗 **Related Feature:** [F-066](../../Features/F_066__Vendor_Induced_Employee_Risk_Tagging.md)

## 📖 User Story
**As a** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`),
**I want** if an employee's primary hardware is from a vendor with a "high" vendor risk rating, increase the employee's hardware risk score.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `alm_hardware` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Cross-referencing VRM (Vendor Risk), ITSM (Asset), and IRM._
*   **WHEN** the action is triggered: _if an employee's primary hardware is from a vendor with a "high" vendor risk rating, increase the employee's hardware risk score._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `mary.jackson.df569c` (Risk Manager) | 1. Navigate to the `alm_hardware` list view.<br>2. Select a target record.<br>3. Execute the action: if an employee's primary hardware is from a vendor with a "high" vendor risk rating, increase the employee's hardware risk score.. | The automation fires perfectly and the records on `alm_hardware` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `mary.jackson.df569c` (Risk Manager) | 1. Trigger the condition: _Cross-referencing VRM (Vendor Risk), ITSM (Asset), and IRM._.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `alm_hardware`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Risk Register Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-risk/concept/risk-register.html)
