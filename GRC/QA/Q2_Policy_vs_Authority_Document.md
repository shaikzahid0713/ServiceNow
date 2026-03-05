# Question: What is the difference between a Policy and an Authority Document?

In ServiceNow GRC, understanding the difference between a **Policy** and an **Authority Document** is fundamental to mastering the Policy and Compliance module. They both contain rules, but they originate from entirely different places and serve different legal and operational purposes.

Here is the core difference:
*   **An Authority Document is an external rule** that the organization *must* follow.
*   **A Policy is an internal rule** that the organization *chooses* to enforce to meet those external requirements.

---

## 1. Detailed Explanation

### Authority Document (`sn_compliance_authority_document`)
An Authority Document represents an external regulation, law, framework, or standard created by a governing body. Your company did not write this document; you are simply subject to it.
*   **Examples:** GDPR, HIPAA, ISO 27001, SOC 2, NIST CSF, PCI-DSS.
*   **Characteristics:** It is generally static (you cannot change the text of GDPR). It applies broadly across an industry or region.
*   **Granular Elements:** An Authority Document is broken down into specific rules called **Citations** (`sn_compliance_citation`). For example, GDPR Article 5 (Data Minimization) would be a Citation under the GDPR Authority Document.

### Policy (`sn_compliance_policy`)
A Policy is an internal document written, approved, and enforced by your own organization's management or board of directors.
*   **Examples:** "Global Information Security Policy", "Employee Acceptable Use Policy", "Remote Work Policy".
*   **Characteristics:** It goes through an internal lifecycle (Draft, Review, Awaiting Approval, Published). It is customized specifically for your company's culture, systems, and processes.
*   **Granular Elements:** A Policy is broken down into specific rules called **Control Objectives** (`sn_compliance_control_objective`). For example, "Employees must change passwords every 90 days" would be a Control Objective under the Information Security Policy.

---

## 2. Why is it implemented this way? (The "Many-to-Many" Mapping)

ServiceNow deliberately separates these two concepts because one internal Policy often satisfies the requirements of *multiple* external Authority Documents.

If you did not have this separation, you would have to create duplicate controls for every regulation. For example, both HIPAA and PCI-DSS require strong passwords. Without the separation, an employee would have to attest to a "HIPAA Password Control" and a "PCI-DSS Password Control".

By separating them, ServiceNow allows you to map **Internal Control Objectives** to **External Citations** via a Many-to-Many (M2M) relationship.

**The Benefit:** The employee only attests to one internal Control ("I changed my password"). When they pass, the system automatically checks the box for both the HIPAA and PCI-DSS compliance audits. This concept is known as **"Test Once, Comply Many."**

---

## 3. Visualizing the Data Model

This Mermaid diagram illustrates how external Authority Documents map to internal Policies, and how their granular child records link together to generate a single Control.

```mermaid
graph TD
    subgraph External Mandates
        AD[Authority Document<br/>e.g., GDPR] -->|Contains Many| CIT[Citation<br/>e.g., Article 5: Data Minimization]
    end

    subgraph Internal Mandates
        POL[Policy<br/>e.g., Data Privacy Policy] -->|Contains Many| CO[Control Objective<br/>e.g., No PII on Local Drives]
    end

    CIT <-->|M2M Mapping<br/>'Test Once, Comply Many'| CO

    subgraph Item Generation Engine
        CO -->|Applied to Entity| ENT[Entity<br/>e.g., John Doe]
    end

    ENT --> C[Control<br/>sn_compliance_control]

    style AD fill:#ffcc80,stroke:#333
    style CIT fill:#ffe0b2,stroke:#333
    style POL fill:#90caf9,stroke:#333
    style CO fill:#bbdefb,stroke:#333
    style C fill:#81c784,stroke:#333
    style ENT fill:#d4e157,stroke:#333
```

### Summary of the Flow:
1. The Government writes the **Authority Document** (GDPR).
2. The Government defines the specific rule as a **Citation** (Article 5).
3. Your CISO writes an internal **Policy** (Data Privacy Policy) to comply with the law.
4. Your CISO extracts a measurable rule as a **Control Objective** (No PII on local drives).
5. The GRC Admin links the Control Objective to the Citation.
6. The system generates a **Control** for the employee based on the Control Objective.
