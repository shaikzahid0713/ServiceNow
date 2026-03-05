# F-045  Control Attestation Delegation Constraints

🔗 **Related Story:** [STRY001045](../Stories/STRY001045/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Prevent managers from delegating Attestations "downward" to their direct reports. Delegation is only allowed laterally or upward.

## Technical Details
* **Tables Involved:** `sys_user_delegate` (intercepted for GRC tasks)
* **Developer Challenge:** Writing a glide query to validate the managerial hierarchy tree on insert.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sys_user_delegate (intercepted for GRC tasks)]
    Actor -->|Executes Action| T0
```
