---
Story: STRY001096
Feature: F-096
State: ⚪ To Do
Sprint: Sprint 4
Story Points: 5
Assignee: Developer
---

# STRY001096:  Management Action Plan  MAP  SLA Enforcer

🔗 **Related Feature:** [F-096](../../Features/F_096__Management_Action_Plan__MAP__SLA_Enforcer.md)

## 📖 User Story
**As a** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`),
**I want** remediation tasks assigned to executives (maps) have a stricter sla. if untouched for 3 days, trigger a massive visual indicator on the audit workspace.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_grc_remediation_task` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Combining SLA definitions with custom flags._
*   **WHEN** the action is triggered: _remediation tasks assigned to executives (maps) have a stricter sla. if untouched for 3 days, trigger a massive visual indicator on the audit workspace._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `sarah.miller.b4e183` (Lead Auditor) | 1. Navigate to **Audit > Engagements**.<br>2. Open an Advanced Audit Engagement and locate the `sn_grc_remediation_task` related list.<br>3. Execute the action: remediation tasks assigned to executives (maps) have a stricter sla. if untouched for 3 days, trigger a massive visual indicator on the audit workspace.. | The automation fires perfectly and the records on `sn_grc_remediation_task` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `sarah.miller.b4e183` (Lead Auditor) | 1. Modify the Audit Task, Milestone, or Observation to match the edge case: _Combining SLA definitions with custom flags._.<br>2. Trigger the state transition or update.<br>3. Verify the Audit scope/budget/status updates correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_grc_remediation_task`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Remediation Tasks](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/task/t_CreateARemediationTask.html)
