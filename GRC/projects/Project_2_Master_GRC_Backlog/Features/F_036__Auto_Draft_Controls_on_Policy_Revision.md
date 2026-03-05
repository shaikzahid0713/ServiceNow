# F-036  Auto Draft Controls on Policy Revision

🔗 **Related Story:** [STRY001036](../Stories/STRY001036/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an active Policy is checked out and a new major version is published, all existing compliant Controls must revert to "Draft" state to be re-attested under the new rules.

## Technical Details
* **Tables Involved:** `sn_compliance_policy`, `sn_compliance_control`
* **Developer Challenge:** Tracking versioning events and cascading state changes to thousands of records safely.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_policy]
    Actor -->|Executes Action| T0
    T1[sn_compliance_control]
    T0 -.->|Updates/Triggers| T1
```
