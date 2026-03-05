# F-034  Policy Exception Renewal Blackout Period

🔗 **Related Story:** [STRY001034](../Stories/STRY001034/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If an employee's Policy Exception expires, they cannot request a new exception for the exact same Control for 30 days.

## Technical Details
* **Tables Involved:** `sn_compliance_policy_exception`
* **Developer Challenge:** Validating historical exception records during the creation of a new one.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_policy_exception]
    Actor -->|Executes Action| T0
```
