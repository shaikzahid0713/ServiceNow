# F-019  Automated Entity Owner Delegation during PTO

🔗 **Related Story:** [STRY001019](../Stories/STRY001019/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee marks themselves as Out of Office in the core platform, temporarily route all GRC approvals/attestations to their delegate.

## Technical Details
* **Tables Involved:** `sys_user_delegate`, `sn_grc_profile`
* **Developer Challenge:** Intercepting the baseline GRC approval routing logic dynamically.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sys_user_delegate]
    Actor -->|Executes Action| T0
    T1[sn_grc_profile]
    T0 -.->|Updates/Triggers| T1
```
