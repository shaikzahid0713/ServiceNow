# Lesson 3: Risk Management and Advanced Risk Management

Welcome to Module 3! So far, we've defined what we care about (Entities: Employees) and the rules they must follow (Policies & Controls: Mandatory Training). But what happens if things go wrong? This is where **Risk Management** and **Advanced Risk Assessment (ARA)** come into play.

---

## 1. What is Risk in ServiceNow GRC?

In ServiceNow, a **Risk** is the potential that a given threat will exploit vulnerabilities of an asset or group of assets and thereby cause harm to the organization.

If our Control is _"Employees must complete annual security awareness training,"_ the corresponding Risk is _"Employees fall victim to a phishing attack due to lack of awareness."_

Just like Policy and Compliance, Risk Management relies heavily on the **Entity** foundation we built in Lesson 1.

---

## 2. The Core Architecture: Frameworks vs. Statements vs. Risks

To manage risks at scale, ServiceNow uses a hierarchical structure similar to Policies and Control Objectives.

```mermaid
graph TD
    RF[Risk Framework<br/>sn_risk_framework] -->|1 to Many| RS[Risk Statement<br/>sn_risk_statement]
    ET[Entity Type<br/>sn_grc_profile_type] -->|1 to Many| ENT[Entity<br/>sn_grc_profile]

    RS <-->|M2M Linkage| ET

    subgraph Item Generation Engine
        direction TB
        RS -->|Multiplies by| ENT
    end

    Item Generation Engine -->|Generates| R[Risk Record<br/>sn_risk_risk<br/>The 'Risk Register']

    style RS fill:#ce93d8,stroke:#333,stroke-width:2px
    style ET fill:#d4e157,stroke:#333,stroke-width:2px
    style R fill:#f48fb1,stroke:#333,stroke-width:2px
```

### A. Risk Framework (`sn_risk_framework`)

A **Risk Framework** is a logical grouping of related risks, often based on industry standards (like ISO 27005, NIST, or COSO) or organizational categories (e.g., "Human Resources Risks" or "IT Security Risks").

- **Scenario Context:** We create a Risk Framework called **"Insider Threat & Employee Risks."**

### B. Risk Statement (`sn_risk_statement`)

A **Risk Statement** is a generic description of a potential risk. It is the template from which actual risk records are generated.

- **Scenario Context:** We create a Risk Statement: **"Loss of sensitive data due to employee negligence."** We link this statement to our "Insider Threat & Employee Risks" Framework.

### C. The Risk Record (`sn_risk_risk`)

This is the actual, trackable instance of a risk applied to a specific Entity. This forms your **Risk Register**.

- **The Magic Engine:** Just like Controls, we link our Entity Type ("All Active Employees") to the Risk Statement ("Loss of sensitive data due to employee negligence").
- _Under the hood:_ The Item Generation engine kicks in. It takes the 10,000 employee Entities and generates 10,000 individual Risk records (e.g., "Risk of John Doe losing sensitive data," "Risk of Jane Smith losing sensitive data").

---

## 3. The Risk Lifecycle & Qualitative Assessment (Standard Risk)

Once the 10,000 Risk records are generated, how do we evaluate how dangerous they are? We perform a **Risk Assessment**.

In the standard Risk Management application, assessments are typically **Qualitative** (using scales like High, Medium, Low based on Impact and Likelihood).

**The Standard Risk Workflow:**

1.  **Draft:** The risk is identified and created.
2.  **Assess:** A Risk Assessment (a survey/questionnaire) is sent to the Risk Owner (e.g., John Doe's manager) asking them to rate the impact and likelihood of this risk.
3.  **Respond:** Based on the assessment score, the organization decides on a Risk Response:
    - _Accept:_ We acknowledge the risk and do nothing.
    - _Mitigate:_ We implement Controls (like our mandatory training) to lower the risk.
    - _Avoid:_ We stop the activity causing the risk.
    - _Transfer:_ We buy insurance.
4.  **Review:** Management reviews the response and the residual risk score (the score _after_ controls are applied).
5.  **Monitor:** The risk is continuously tracked.
6.  **Retire:** The risk is no longer applicable.

---

## 4. Enter Advanced Risk Assessment (ARA)

Standard qualitative risk (High/Medium/Low) is subjective. A "High" impact to one manager might be "Medium" to another. **Advanced Risk Assessment (ARA)** introduces robust, methodology-driven, and **Quantitative** risk scoring.

ARA allows you to:

- Assess risks using financial values (e.g., "This risk could cost us $500,000").
- Assess risks across multiple dimensions concurrently (e.g., assessing the same risk for its impact on IT, Reputational impact, and Financial impact).
- Perform Object-based assessments (assessing any record in ServiceNow, not just Entities).

### Key Concepts in ARA:

- **RAM (Risk Assessment Methodology):** The engine of ARA. It defines exactly how a risk should be calculated (Factors, Scoring logic, Matrix). You can have different RAMs for Operational Risk, IT Risk, etc.
- **Risk Events (`sn_risk_advanced_risk_event`):** While a Risk is _potential_ harm, a Risk Event is harm that has _actually happened_.
  - _Scenario Context:_ John Doe actually clicks a phishing link and exposes customer data. We log a Risk Event. This event is tied back to John Doe's Entity and the original Risk record, providing historical data that can automatically increase the risk score in future assessments!

---

## 5. Core Tables Summary

| Display Name                 | Table Name                         | Purpose                                                  |
| :--------------------------- | :--------------------------------- | :------------------------------------------------------- |
| **Risk Framework**           | `sn_risk_framework`                | The overarching category (e.g., HR Risks).               |
| **Risk Statement**           | `sn_risk_statement`                | The generic template (e.g., Data Loss by Employee).      |
| **Risk**                     | `sn_risk_risk`                     | The specific risk tied to an Entity (The Risk Register). |
| **Risk Assessment**          | `sn_risk_assessment`               | The standard qualitative survey instance.                |
| **Advanced Risk Assessment** | `sn_risk_advanced_risk_assessment` | The robust, methodology-driven assessment instance.      |
| **Risk Event**               | `sn_risk_advanced_risk_event`      | A realized risk (an incident that actually occurred).    |

---

## 📚 Official ServiceNow Documentation Links

- [Risk Management Overview](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-risk/concept/risk-management-overview.html)
- [Advanced Risk Assessment (ARA)](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-risk/concept/advanced-risk-assessment.html)
- [Risk Events](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-risk/concept/risk-events-overview.html)

---

## 🎯 Next Steps & Your Turn!

We now understand how to define risks and assess their impact, both qualitatively and quantitatively. We also learned how actual incidents (Risk Events) tie back into the system.

In **Module 5 & 6**, we will step into the shoes of the internal auditor. How does the Audit team come in and verify that the Controls (Lesson 2) are actually mitigating these Risks (Lesson 3)?

**Do you have any questions about Risk Statements, the Risk Register, or how Advanced Risk differs from Standard Risk? Ask away!**
