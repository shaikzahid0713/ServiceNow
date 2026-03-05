# F-069  Automated Risk Retirement on Control Deactivation

🔗 **Related Story:** [STRY001069](../Stories/STRY001069.md)

## Detailed Input and Output Explanation
**Input / Trigger Condition:** If all controls mitigating a specific Risk are retired, flag the Risk as "Unmitigated" and block retirement until a new control is proposed.

## Technical Details
* **Tables Involved:** `sn_risk_m2m_risk_control`
* **Developer Challenge:** Validating M2M relationships before allowing state changes.

## Architecture & Data Flow
```mermaid
graph TD
    Actor(["RiskManager"])
    T0[sn_risk_m2m_risk_control]
    Actor -->|Executes Action| T0
```
