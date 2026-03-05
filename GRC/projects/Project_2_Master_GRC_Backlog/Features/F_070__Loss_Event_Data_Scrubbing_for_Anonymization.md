# F-070  Loss Event Data Scrubbing for Anonymization

🔗 **Related Story:** [STRY001070](../Stories/STRY001070/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** When an employee leaves, their name must be scrubbed from all past Risk Events (replaced with "Redacted") for privacy, but the financial loss data must remain.

## Technical Details
* **Tables Involved:** `sn_risk_advanced_risk_event`
* **Developer Challenge:** Writing a Business Rule on `sys_user` deletion/deactivation that updates historical GRC records.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_advanced_risk_event]
    Actor -->|Executes Action| T0
```
