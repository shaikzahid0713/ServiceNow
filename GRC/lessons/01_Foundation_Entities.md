# Lesson 1: GRC Foundations, Entities, and Entity Scoping

Welcome to your first lesson in ServiceNow Governance, Risk, and Compliance (GRC) — often referred to as Integrated Risk Management (IRM).

Before we dive into creating policies or assessing risks, we must understand the core foundation of ServiceNow GRC: **Entities**. If you don't set up your Entities correctly, the rest of your GRC implementation will fall apart.

---

## 1. What is an Entity? (The "What" and "Why")

In simple terms, an **Entity** (formerly known as a Profile) is _anything_ in your organization that you want to monitor for compliance, assess for risk, or audit.

Instead of writing a generic policy like "All Servers must be secure," ServiceNow allows you to map that policy directly to specific, tangible things (Entities).

**Entities can be:**

- **People:** Employees, Contractors, Vendors.
- **Places:** Data Centers, Branch Offices, Regions.
- **Things:** Servers, Applications, Databases, Laptops.
- **Abstract Concepts:** Departments, Business Services, Processes.

### The Scenario: Employees as Entities

Let's use the scenario you requested: **Employees**.
Imagine you are the Chief Information Security Officer (CISO). You have a policy: _"All employees must complete Annual Security Awareness Training."_

Instead of manually tracking an Excel spreadsheet of 10,000 employees, we want ServiceNow to do the heavy lifting. We need to tell the GRC system that "Employees" are something we care about.

---

## 2. The Core Entity Architecture (How it works under the hood)

To manage entities at scale, ServiceNow uses three main concepts: **Entity Classes**, **Entity Types**, and the **Entities** themselves.

Let's break down the data model and the core tables involved.

```mermaid
graph TD
    subgraph Core Platform
        T[Target Table<br/>e.g., sys_user]
    end

    subgraph GRC Scoping
        ET[Entity Type<br/>sn_grc_profile_type]
        EF[Entity Filter<br/>sn_grc_enrichment_query]
        ENT[Entity<br/>sn_grc_profile]
        EC[Entity Class<br/>sn_grc_entity_class]
        ER[Entity Class Rule<br/>sn_grc_entity_class_rule]
    end

    EF -->|Queries| T
    ET -->|Contains| EF
    ET -->|Auto-generates| ENT
    ENT -.->|References record in| T
    ER -->|Assigns class based on table| EC
    ENT -->|Tagged with| EC

    style ET fill:#d4e157,stroke:#333,stroke-width:2px
    style ENT fill:#81c784,stroke:#333,stroke-width:2px
    style T fill:#bbdefb,stroke:#333
```

### A. Entity Class (`sn_grc_entity_class`)

**Concept:** A high-level, hierarchical categorization of your entities. Think of this as the "Tag" or "Label" that tells reporting dashboards what _kind_ of thing this is. Classes can have parents and children (e.g., Class: `Hardware` -> Child Class: `Server`).

- **Scenario Context:** We create an Entity Class called **"Personnel"**.

### B. Entity Type (`sn_grc_profile_type`)

**Concept:** This is the **Automated Engine / Query Builder**. You do NOT want to manually create 10,000 entities for your employees. Instead, you create an Entity Type, which contains a filter condition mapped to a specific ServiceNow table.

- **Scenario Context:** We create an Entity Type called **"All Active Employees"**. We set the filter condition: Table = `sys_user` (Users), Condition = `Active is true AND Employee Number is not empty`.
- _Under the hood:_ When you save this Entity Type, a background scheduled job runs. It looks at the `sys_user` table, finds the 10,000 matching records, and dynamically generates 10,000 Entity records. If an employee leaves and their user record is marked inactive, the GRC system automatically retires their corresponding Entity.

### C. Entity (`sn_grc_profile`)

**Concept:** The actual, individual record that gets created by the Entity Type.

- **Scenario Context:** The system creates Entity records for "John Doe", "Jane Smith", etc.
- _Under the hood:_ An Entity record is essentially a "wrapper." John Doe's Entity record has a reference field (`applies_to`) that points directly back to John Doe's actual User record (`sys_user`) in the platform.

### D. Entity Class Rules (`sn_grc_entity_class_rule`)

**Concept:** When the automated engine (Entity Type) creates an Entity, how does it know what Entity Class to assign it to? You define rules for this.

- **Scenario Context:** Rule: "Any entity created from the `sys_user` table gets assigned the Entity Class **'Personnel'**."

---

## 3. The Entity Flow (Step-by-Step Scenario)

Here is exactly how you would configure this in a fresh ServiceNow instance.

1.  **Define the Class:**
    - Navigate to _GRC Administration > Entity Classes_.
    - Create a new Class named "Personnel".
2.  **Define the Class Rule:**
    - Navigate to _GRC Administration > Entity Class Rules_.
    - Create a rule: Table = `sys_user`, Class = `Personnel`.
3.  **Create the Entity Type (The Engine):**
    - Navigate to _Entity Scoping > Entity Types_.
    - Name: "All Active Employees".
    - In the "Entity Filters" related list, create a new filter:
      - Table: `sys_user`
      - Conditions: `Active = true`
4.  **Watch the Magic Happen:**
    - ServiceNow queries the `sys_user` table.
    - It populates the `sn_grc_profile` table with individual entities.
    - Every entity is automatically tagged with the "Personnel" class.

---

## 4. Why did we do all this? (The Payoff)

Now that we have 10,000 Employee Entities, what do we do with them? This connects to the upcoming modules:

- **Policy & Compliance:** We take our "Annual Security Training Policy" and map it to the "All Active Employees" Entity Type. GRC will automatically generate 10,000 **Controls** (one for each employee) to track if they specifically have completed the training.
- **Risk:** We can identify a Risk: "Employee falls for a phishing scam." We map this to the Entity Type. Now we have 10,000 **Risks**, and we can assess specific departments (aggregating the entities) to see who is most vulnerable.

---

## 5. Core Tables Summary

As a technical expert, you need to know the actual table names to query lists or build scripts.

| Display Name                    | Table Name                        | Purpose                                                                                                                |
| :------------------------------ | :-------------------------------- | :--------------------------------------------------------------------------------------------------------------------- |
| **Entity**                      | `sn_grc_profile`                  | The individual record (e.g., John Doe). Note the legacy name "profile".                                                |
| **Entity Type**                 | `sn_grc_profile_type`             | The logical grouping/engine (e.g., All Active Employees).                                                              |
| **Entity Filter**               | `sn_grc_enrichment_query`         | The condition defining what records to pull into the Entity Type.                                                      |
| **Entity Class**                | `sn_grc_entity_class`             | The classification tag (e.g., Personnel).                                                                              |
| **Entity to Entity Type (m2m)** | `sn_grc_m2m_profile_profile_type` | A many-to-many table. An entity (John Doe) can belong to multiple types ("All Employees" and "System Administrators"). |

---

## 📚 Official ServiceNow Documentation Links

- [Entity Scoping Overview](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-common/concept/entity-scoping.html)
- [Create an Entity Type](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-common/task/create-a-profile-type.html)
- [Entity Classes and Rules](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-common/concept/c_EntityClasses.html)

---

## 🎯 Next Steps & Your Turn!

This covers the foundational architecture. Everything in GRC relies on this `sn_grc_profile` table.

**Do you have any questions about Entities, Entity Types, or how the automated creation process works? Ask away, and I will generate a specific Q&A document for you!**

_(If you are ready to move on, let me know, and we will proceed to Module 2: Policy and Compliance Management!)_
