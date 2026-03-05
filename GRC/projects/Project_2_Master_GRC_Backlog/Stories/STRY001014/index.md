---
Story: STRY001014
Feature: F-014
State: ⚪ To Do
Sprint: Sprint 1
Story Points: 5
Assignee: Developer
---

# STRY001014:  Entity Filter Performance Guardrail

🔗 **Related Feature:** [F-014](../../Features/F_014__Entity_Filter_Performance_Guardrail.md)

## 📖 User Story
**As a** GRC Administrator (`sn_grc.admin`) & Business Owner (`snc_internal`),
**I want** abort the creation of an entity filter (`sn_grc_enrichment_query`) if the preview count exceeds 50,000 records, logging a warning event.,
**So that** we satisfy the complex compliance and operational requirements defined in our edge cases.

## 📝 Elaborated Acceptance Criteria
*   **GIVEN** the `sn_grc_enrichment_query` table has matching records configured,
*   **AND** the system encounters the specific edge-case condition: _Executing a background `GlideAggregate` count asynchronously before allowing the record save to commit._
*   **WHEN** the action is triggered: _abort the creation of an entity filter (`sn_grc_enrichment_query`) if the preview count exceeds 50,000 records, logging a warning event._
*   **THEN** the backend automation processes the logic successfully.
*   **AND** the resulting records are updated without manual intervention, maintaining referential integrity.

## 🧪 Test Execution Plan & Edge Cases
*You must impersonate the designated user to ensure ACLs and OOB security constraints do not block the automation.*

| Test Case ID | Impersonate User | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** (Standard) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Navigate to the `sn_grc_enrichment_query` list view.<br>2. Select a target record.<br>3. Execute the action: abort the creation of an entity filter (`sn_grc_enrichment_query`) if the preview count exceeds 50,000 records, logging a warning event.. | The automation fires perfectly and the records on `sn_grc_enrichment_query` are updated according to the requirement. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-002** (Edge Case) | `william.thomas.a9bdfb` (GRC Administrator) | 1. Trigger the condition: _Executing a background `GlideAggregate` count asynchronously before allowing the record save to commit._.<br>2. Verify the background script or Business Rule processes the data securely. | The automation successfully handles the developer challenge without throwing system errors or infinite loops. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |
| **TC-003** (Security) | `alex.smith.c2f10b` (Standard Employee) | 1. Attempt to trigger the automation manually.<br>2. Try to view the restricted resulting records on `sn_grc_enrichment_query`. | The action is blocked by ACLs or Business Rules, maintaining OOB security. | [ ] Pass <br> [ ] Fail <br> [ ] Blocked |


## 📚 Helpful Implementation Links
* [ServiceNow Developer API Reference](https://developer.servicenow.com/dev.do#!/reference)
