---
Story: STRY001100
Feature: F-100
State: ⚪ To Do
Sprint: Sprint 4
Story Points: 5
Assignee: Developer
---

# STRY001100:  Audit Closeout Checklist Enforcer

🔗 **Related Feature:** [F-100](../../Features/F_100__Audit_Closeout_Checklist_Enforcer.md)

## 📖 User Story
**As a** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`),
**I want** prevent closing an engagement unless: all issues have remediation tasks, timecards are approved, and the final report attachment exists.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_audit_engagement` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _A massive `onBefore` update Business Rule performing multiple aggregate checks across 4 different tables._
*   **WHEN** the action is triggered: _prevent closing an engagement unless: all issues have remediation tasks, timecards are approved, and the final report attachment exists._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `sarah.miller.b4e183` (Lead Auditor) | 1. Navigate to **Audit > Engagements**.<br>2. Open an Advanced Audit Engagement and locate the `sn_audit_engagement` related list.<br>3. Execute the action: prevent closing an engagement unless: all issues have remediation tasks, timecards are approved, and the final report attachment exists.. | The automation fires perfectly and the records on `sn_audit_engagement` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `sarah.miller.b4e183` (Lead Auditor) | 1. Modify the Audit Task, Milestone, or Observation to match the edge case: _A massive `onBefore` update Business Rule performing multiple aggregate checks across 4 different tables._.<br>2. Trigger the state transition or update.<br>3. Verify the Audit scope/budget/status updates correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_audit_engagement`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [Audit Engagement Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-audit/concept/audit-management-overview.html)
