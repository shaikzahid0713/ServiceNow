---
Story: STRY001057
Feature: F-057
State: ⚪ To Do
Sprint: Sprint 3
Story Points: 5
Assignee: Developer
---

# STRY001057:  Inherent Risk Auto Calculator based on Employee Access

🔗 **Related Feature:** [F-057](../../Features/F_057__Inherent_Risk_Auto_Calculator_based_on_Employee_Access.md)

## 📖 User Story
**As a** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`),
**I want** calculate inherent risk based on ad groups. if an employee has "domain admin", their inherent risk is statically locked to "critical".,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sys_user_grmember` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Mapping core platform ITSM access levels directly into ARA factor inputs._
*   **WHEN** the action is triggered: _calculate inherent risk based on ad groups. if an employee has "domain admin", their inherent risk is statically locked to "critical"._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `mary.jackson.df569c` (Risk Manager) | 1. Navigate to the `sys_user_grmember` list view.<br>2. Select a target record.<br>3. Execute the action: calculate inherent risk based on ad groups. if an employee has "domain admin", their inherent risk is statically locked to "critical".. | The automation fires perfectly and the records on `sys_user_grmember` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `mary.jackson.df569c` (Risk Manager) | 1. Trigger the condition: _Mapping core platform ITSM access levels directly into ARA factor inputs._.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sys_user_grmember`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [User Administration Docs](https://docs.servicenow.com/bundle/vancouver-platform-administration/page/administer/users-and-groups/concept/c_Users.html)
* [Risk Register Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-risk/concept/risk-register.html)
