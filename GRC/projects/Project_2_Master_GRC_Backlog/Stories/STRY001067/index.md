---
Story: STRY001067
Feature: F-067
State: ⚪ To Do
Sprint: Sprint 3
Story Points: 5
Assignee: Developer
---

# STRY001067:  Unmitigated Risk Heatmap Snapshotter

🔗 **Related Feature:** [F-067](../../Features/F_067__Unmitigated_Risk_Heatmap_Snapshotter.md)

## 📖 User Story
**As a** Risk Manager (`sn_risk.manager`) & Business Owner (`snc_internal`),
**I want** take a snapshot of the risk heatmap data at 11:59 pm on the last day of the quarter and store it for historical trend reporting.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_risk_risk` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Custom snapshot tables and data preservation scripts._
*   **WHEN** the action is triggered: _take a snapshot of the risk heatmap data at 11:59 pm on the last day of the quarter and store it for historical trend reporting._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `mary.jackson.df569c` (Risk Manager) | 1. Navigate to the `sn_risk_risk` list view.<br>2. Select a target record.<br>3. Execute the action: take a snapshot of the risk heatmap data at 11:59 pm on the last day of the quarter and store it for historical trend reporting.. | The automation fires perfectly and the records on `sn_risk_risk` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `mary.jackson.df569c` (Risk Manager) | 1. Trigger the condition: _Custom snapshot tables and data preservation scripts._.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_risk_risk`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Risk Register Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-risk/concept/risk-register.html)
