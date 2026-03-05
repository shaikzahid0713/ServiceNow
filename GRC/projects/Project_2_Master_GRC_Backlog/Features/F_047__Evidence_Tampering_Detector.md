# F-047  Evidence Tampering Detector

🔗 **Related Story:** [STRY001047](../Stories/STRY001047/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Calculate an MD5 Hash of attachments uploaded as evidence. If the same hash was uploaded for a previous year's attestation, flag it as "Duplicate Evidence".

## Technical Details
* **Tables Involved:** `sys_attachment`, `sn_compliance_control`
* **Developer Challenge:** Interacting with the `GlideDigest` API on binary attachment data.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sys_attachment]
    Actor -->|Executes Action| T0
    T1[sn_compliance_control]
    T0 -.->|Updates/Triggers| T1
```
