# F-013  Bulk Entity Reassignment Safeguard limits

🔗 **Related Story:** [STRY001013](../Stories/STRY001013/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** Prevent any user from updating the "Owner" of more than 50 Entities at once via List Edit to prevent accidental mass-reassignments.

## Technical Details
* **Tables Involved:** `sn_grc_profile`
* **Developer Challenge:** Implementing an `onCellEdit` client script paired with an `onBefore` Business Rule counter.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRCAdministrator"])
    T0[sn_grc_profile]
    Actor -->|Executes Action| T0
```
