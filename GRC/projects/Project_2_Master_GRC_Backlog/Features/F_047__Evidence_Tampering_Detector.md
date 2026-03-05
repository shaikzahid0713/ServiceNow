# F-047: Evidence Tampering Detector

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Calculate an MD5 Hash of attachments uploaded as evidence. If the same hash was uploaded for a previous year's attestation, flag it as "Duplicate Evidence".

## Technical Details
* **Tables Involved:** `sys_attachment`, `sn_compliance_control`
* **Developer Challenge:** Interacting with the `GlideDigest` API on binary attachment data.

## Acceptance Criteria
* **Tester:** Compliance Manager (`sn_compliance.manager`) & Business Owner (`snc_internal`)
* **AC:** GIVEN the Compliance Manager (`sn_compliance.manager`) or System is executing the workflow, CALCULATE AN MD5 HASH OF ATTACHMENTS UPLOADED AS EVIDENCE. IF THE SAME HASH WAS UPLOADED FOR A PREVIOUS YEAR'S ATTESTATION, THEN verify that flag it as "Duplicate Evidence".
* **Expected Output:** The automation triggers successfully under the Persona's security scope. Records in [`sys_attachment`, `sn_compliance_control`] are updated appropriately without manual intervention.

## Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sys_attachment]
    Actor -->|Executes Action| T0
    T1[sn_compliance_control]
    T0 -.->|Updates/Triggers| T1
```
