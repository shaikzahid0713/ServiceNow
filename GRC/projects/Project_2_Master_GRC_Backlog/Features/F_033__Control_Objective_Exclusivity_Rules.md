# F-033  Control Objective Exclusivity Rules

🔗 **Related Story:** [STRY001033](../Stories/STRY001033/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Ensure an employee Entity is never assigned two mutually exclusive Control Objectives (e.g., "Must Use Windows" and "Must Use Mac").

## Technical Details
* **Tables Involved:** `sn_compliance_control`
* **Developer Challenge:** Creating a custom M2M table for "Mutually Exclusive Objectives" and writing an abort Business Rule on Control generation.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_control]
    Actor -->|Executes Action| T0
```
