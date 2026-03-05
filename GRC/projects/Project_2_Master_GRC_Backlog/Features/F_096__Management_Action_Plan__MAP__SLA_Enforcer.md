# F-096: Management Action Plan (MAP) SLA Enforcer

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Remediation Tasks assigned to Executives (MAPs) have a stricter SLA. If untouched for 3 days, trigger a massive visual indicator on the Audit Workspace.

## Technical Details
* **Tables Involved:** `sn_grc_remediation_task`
* **Developer Challenge:** Combining SLA definitions with custom flags.

## Acceptance Criteria
* **Tester:** Lead Auditor (`sn_audit.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Lead Auditor (`sn_audit.manager`) or System is executing the workflow, REMEDIATION TASKS ASSIGNED TO EXECUTIVES (MAPS) HAVE A STRICTER SLA. IF UNTOUCHED FOR 3 DAYS, THEN verify that trigger a massive visual indicator on the Audit Workspace.
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sn_grc_remediation_task`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["LeadAuditor"])
    T0[sn_grc_remediation_task]
    Actor -->|Executes Action| T0
```
