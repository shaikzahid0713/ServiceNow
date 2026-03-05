# F-026  Policy Exception SLA Escalation Matrix

🔗 **Related Story:** [STRY001026](../Stories/STRY001026/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If a Policy Exception is awaiting approval for >5 days, auto-escalate it to the approver's manager. If >10 days, escalate to the CISO.

## Technical Details
* **Tables Involved:** `sn_compliance_policy_exception`, `sysapproval_approver`
* **Developer Challenge:** Dynamically shifting approval records without breaking the workflow context.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_policy_exception]
    Actor -->|Executes Action| T0
    T1[sysapproval_approver]
    T0 -.->|Updates/Triggers| T1
```
