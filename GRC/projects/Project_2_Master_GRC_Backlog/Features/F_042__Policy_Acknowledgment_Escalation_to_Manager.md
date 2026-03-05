# F-042  Policy Acknowledgment Escalation to Manager

🔗 **Related Story:** [STRY001042](../Stories/STRY001042/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee does not acknowledge a new Policy within 14 days, auto-assign the acknowledgment task to their manager.

## Technical Details
* **Tables Involved:** `sn_compliance_policy_acknowledgement`
* **Developer Challenge:** Reassigning assessment tasks requires modifying the underlying `asmt_assessment_instance`.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_policy_acknowledgement]
    Actor -->|Executes Action| T0
```
