---
Story: STRY001082
Feature: F-082
State: ⚪ To Do
Sprint: Sprint 4
Story Points: 5
Assignee: Developer
---

# STRY001082:  Auditor Independence Validator  Conflict of Interest

🔗 **Related Feature:** [F-082](../../Features/F_082__Auditor_Independence_Validator__Conflict_of_Interest.md)

## 📖 User Story
**As a** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`),
**I want** prevent an auditor from being assigned an engagement if their own `sn_grc_profile` belongs to the department being audited.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_audit_engagement` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Comparing the assigned_
*   **WHEN** the action is triggered: _prevent an auditor from being assigned an engagement if their own `sn_grc_profile` belongs to the department being audited._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `sarah.miller.b4e183` (Lead Auditor) | 1. Navigate to **Audit > Engagements**.<br>2. Open an Advanced Audit Engagement and locate the `sn_audit_engagement` related list.<br>3. Execute the action: prevent an auditor from being assigned an engagement if their own `sn_grc_profile` belongs to the department being audited.. | The automation fires perfectly and the records on `sn_audit_engagement` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `sarah.miller.b4e183` (Lead Auditor) | 1. Modify the Audit Task, Milestone, or Observation to match the edge case: _Comparing the assigned_.<br>2. Trigger the state transition or update.<br>3. Verify the Audit scope/budget/status updates correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_audit_engagement`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [User Administration Docs](https://docs.servicenow.com/bundle/vancouver-platform-administration/page/administer/users-and-groups/concept/c_Users.html)
* [Entity Scoping Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-common/concept/entity-scoping.html)
* [Audit Engagement Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-audit/concept/audit-management-overview.html)
