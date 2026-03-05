# Lesson 2: Policy and Compliance - Lifecycle, Objectives, and Controls

Welcome to Module 2! In Lesson 1, we built our foundation by creating an **Entity Type** called "All Active Employees," which automatically generated 10,000 individual **Entities** (one for each employee).

Now, we need to hold those entities accountable. How do we ensure every single employee complies with our company rules? This is where the **Policy and Compliance Management** module comes in.

---

## 1. The Core Architecture: Policies vs. Control Objectives

Many beginners confuse Policies and Control Objectives. In ServiceNow GRC, they serve two distinct but connected purposes.

### A. The Policy (`sn_compliance_policy`)

A **Policy** is the overarching document. It represents the official corporate mandate. It usually contains a lot of text, an owner, and a formal review cycle.

- **Scenario Context:** We create a Policy called **"Global Information Security Policy."**
- **The Lifecycle:** Policies go through a strict workflow:
  1.  **Draft:** The author writes the policy.
  2.  **Review:** Subject Matter Experts (SMEs) review the text.
  3.  **Awaiting Approval:** Formal sign-off by leadership (e.g., the CISO).
  4.  **Published:** The policy is now active and visible to the organization.
  5.  **Retired:** The policy is no longer in effect.

### B. The Control Objective (`sn_compliance_control_objective`)

_Note: In older versions of ServiceNow, this was called a "Policy Statement."_

While a Policy is a large document, a **Control Objective** is a granular, specific, and measurable requirement extracted from that policy. A single Policy can have many Control Objectives.

- **Scenario Context:** From our "Global Information Security Policy," we extract a specific requirement: **"Employees must complete annual security awareness training."** We create a Control Objective for this.
- _Under the hood:_ The relationship between Policies and Control Objectives is Many-to-Many (M2M). A Policy can have multiple Control Objectives, and a Control Objective (like "Strong Passwords") can be linked to multiple Policies.

---

## 2. The Magic Engine: Generating Controls

Now we reach the most powerful automation in ServiceNow GRC: **Item Generation**.

```mermaid
graph TD
    P[Policy<br/>sn_compliance_policy] -->|1 to Many| CO[Control Objective<br/>sn_compliance_control_objective]
    ET[Entity Type<br/>sn_grc_profile_type] -->|1 to Many| ENT[Entity<br/>sn_grc_profile]

    CO <-->|M2M Linkage| ET

    subgraph Item Generation Engine
        direction TB
        CO -->|Multiplies by| ENT
    end

    Item Generation Engine -->|Generates| C[Control<br/>sn_compliance_control]

    style CO fill:#ffcc80,stroke:#333,stroke-width:2px
    style ET fill:#d4e157,stroke:#333,stroke-width:2px
    style C fill:#ef9a9a,stroke:#333,stroke-width:2px
```

We have our Control Objective (_"Employees must complete training"_), and from Lesson 1, we have our Entity Type (_"All Active Employees"_).

How do we marry them?

1.  Navigate to your Control Objective.
2.  Scroll down to the **Entity Types** related list.
3.  Click **Add** and select our "All Active Employees" Entity Type.

### What happens under the hood?

The moment you link an Entity Type to a Control Objective, the ServiceNow **Item Generation** scheduled jobs kick in.
The system looks at the 10,000 individual Entities (John Doe, Jane Smith, etc.) inside that Entity Type. For every single Entity, it automatically generates a **Control** record.

You just turned one rule into 10,000 trackable assignments in seconds!

---

## 3. The Control (`sn_compliance_control`)

A **Control** is the actual, trackable instance of a Control Objective applied to a specific Entity.

- **Scenario Context:**
  - Control 1: "John Doe must complete annual security awareness training." (Owner: John Doe)
  - Control 2: "Jane Smith must complete annual security awareness training." (Owner: Jane Smith)

### The Control Lifecycle

Once the 10,000 Controls are generated, they start in the **Draft** state. To enforce compliance, they move through this flow:

1.  **Draft:** Newly created.
2.  **Attest:** The system sends an assessment (Attestation) to the Control Owner (e.g., John Doe) asking, "Have you completed your training? Provide evidence."
3.  **Review:** A compliance manager reviews the evidence provided by the owner.
4.  **Monitor:** The control is active and compliant. (We will learn about automated Indicators later, which can monitor controls continuously without human intervention!)
5.  **Retire:** The control is no longer needed (e.g., if John Doe leaves the company, his Entity is retired, which automatically retires his Control).

---

## 4. The Data Model & Core Tables Summary

If you are building reports or writing scripts, these are the core tables for Policy and Compliance:

| Display Name                  | Table Name                                  | Purpose                                                                                      |
| :---------------------------- | :------------------------------------------ | :------------------------------------------------------------------------------------------- |
| **Policy**                    | `sn_compliance_policy`                      | The overarching document (e.g., Global InfoSec Policy).                                      |
| **Control Objective**         | `sn_compliance_control_objective`           | The granular rule (e.g., Annual Training).                                                   |
| **Policy to Objective (m2m)** | `sn_compliance_m2m_policy_policy_statement` | Links the document to its specific rules.                                                    |
| **Control**                   | `sn_compliance_control`                     | The actual requirement applied to an Entity.                                                 |
| **Control to Objective**      | _N/A (Reference Field)_                     | A Control has a reference field `policy_statement` pointing to its parent Control Objective. |
| **Control to Entity**         | _N/A (Reference Field)_                     | A Control has a reference field `profile` pointing to its Entity.                            |

---

## 📚 Official ServiceNow Documentation Links

- [Policy Management Overview](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/concept/policy-management-overview.html)
- [Create a Control Objective](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/task/t_CreateAPolicyStatement.html)
- [Controls and Item Generation](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/concept/c_Controls.html)

---

## 🎯 Next Steps & Your Turn!

We now have 10,000 Controls assigned to our employees. But how do we actually get them to say "Yes, I did the training"?

In **Lesson 3**, we will dive into **Attestations** (surveys) and **Policy Exceptions** (what happens when an employee is on a 6-month leave and can't take the training right now).

**Do you have any questions about how Policies, Control Objectives, and Controls interact? Ask your questions, and I will generate a dedicated Q&A file for you!**
