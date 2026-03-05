---
Story: STRY001088
Feature: F-088
State: ⚪ To Do
Sprint: Sprint 4
Story Points: 5
Assignee: Developer
---

# STRY001088:  Issue Aging Escalation to Board

🔗 **Related Feature:** [F-088](../../Features/F_088__Issue_Aging_Escalation_to_Board.md)

## 📖 User Story
**As a** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`),
**I want** issues open for >180 days automatically trigger a pdf generation of the issue details and email it to the "board of directors" group.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_grc_issue` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Utilizing the Document Template API or PDF generator from a Scheduled Job._
*   **WHEN** the action is triggered: _issues open for >180 days automatically trigger a pdf generation of the issue details and email it to the "board of directors" group._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `sarah.miller.b4e183` (Lead Auditor) | 1. Navigate to **Audit > Engagements**.<br>2. Open an Advanced Audit Engagement and locate the `sn_grc_issue` related list.<br>3. Execute the action: issues open for >180 days automatically trigger a pdf generation of the issue details and email it to the "board of directors" group.. | The automation fires perfectly and the records on `sn_grc_issue` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `sarah.miller.b4e183` (Lead Auditor) | 1. Modify the Audit Task, Milestone, or Observation to match the edge case: _Utilizing the Document Template API or PDF generator from a Scheduled Job._.<br>2. Trigger the state transition or update.<br>3. Verify the Audit scope/budget/status updates correctly. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_grc_issue`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [GRC Issues Docs](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/concept/c_Issues.html)
