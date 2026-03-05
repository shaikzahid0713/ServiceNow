# F-027  Attestation Fatigue Preventer

🔗 **Related Story:** [STRY001027](../Stories/STRY001027/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee receives more than 5 control attestations in a week, bundle them into a single custom task, suspending the individual attestations until the bundle is complete.

## Technical Details
* **Tables Involved:** `asmt_assessment_instance`, `sn_compliance_control`
* **Developer Challenge:** Intercepting the baseline Assessment engine before it sends the emails.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[asmt_assessment_instance]
    Actor -->|Executes Action| T0
    T1[sn_compliance_control]
    T0 -.->|Updates/Triggers| T1
```
