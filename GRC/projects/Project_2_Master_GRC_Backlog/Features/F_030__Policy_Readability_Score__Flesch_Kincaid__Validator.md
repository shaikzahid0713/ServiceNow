# F-030  Policy Readability Score  Flesch Kincaid  Validator

🔗 **Related Story:** [STRY001030](../Stories/STRY001030/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** On the Policy form, an "Analyze Readability" UI Action calculates the Flesch-Kincaid score of the Description field. It prevents moving to "Review" if the score is too complex for general employees.

## Technical Details
* **Tables Involved:** `sn_compliance_policy`
* **Developer Challenge:** Writing the text-parsing algorithm in pure JavaScript (Regex/String manipulation).

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["ComplianceManager"])
    T0[sn_compliance_policy]
    Actor -->|Executes Action| T0
```
