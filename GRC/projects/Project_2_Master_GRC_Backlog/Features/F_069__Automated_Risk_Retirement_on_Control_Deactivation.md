# F-069  Automated Risk Retirement on Control Deactivation

🔗 **Related Story:** [STRY001069](../Stories/STRY001069/index.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If all controls mitigating a specific Risk are retired, flag the Risk as "Unmitigated" and block retirement until a new control is proposed.

## Technical Details
* **Tables Involved:** `sn_risk_m2m_risk_control`
* **Developer Challenge:** Validating M2M relationships before allowing state changes.


### 🚨 Advanced Module Requirements (Advanced Risk / ARA)
To fulfill this feature, you MUST strictly utilize the Advanced Risk Assessment (ARA) engine:
1. **Risk Assessment Methodologies (RAMs):** Ensure your solution relies on RAM calculations rather than the legacy Qualitative score.
2. **Risk Factors:** If configuring new metrics, build them as Manual or Automated Risk Factors attached to the RAM.
3. **Risk Events:** Any historical data referenced must utilize the `sn_risk_advanced_risk_event` table.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_m2m_risk_control]
    Actor -->|Executes Action| T0
```
