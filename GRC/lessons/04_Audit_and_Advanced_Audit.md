# Lesson 4: Audit Management and Advanced Audit Management

Welcome to Module 4!

Let's recap our journey so far:

1. **Foundation:** We defined our **Entities** (e.g., 10,000 Employees).
2. **Compliance:** We assigned them **Controls** (e.g., "Must complete Annual Security Training").
3. **Risk:** We assessed the **Risks** if they don't comply (e.g., "Phishing attacks leading to data breach").

Now, we must ask the golden question of GRC: **"How do we know the controls are actually working?"**

You cannot just take an employee's word for it. You must "Trust, but Verify." This is where the Internal Audit team steps in using the **Audit Management** and **Advanced Audit** modules.

---

## 1. What is Audit Management?

Audit Management in ServiceNow is essentially a specialized project management tool for auditors. It allows an audit team to scope an audit, perform tests to verify that Controls are effective, document their findings, and force the business to fix any gaps.

### The Scenario: The 2024 Security Awareness Audit

Imagine you are the Lead Internal Auditor. The Board of Directors wants to know if the company is truly protected against phishing. You decide to audit the "Annual Security Training" controls we built in Lesson 2.

---

## 2. The Core Architecture: The Anatomy of an Audit

To execute our scenario, we will use several core components in the Audit application.

```mermaid
graph TD
    AE[Audit Engagement<br/>sn_audit_engagement] -->|Defines| Scope[Scope: Entities, Risks, Controls]
    AE -->|Contains| AT[Audit Tasks<br/>sn_audit_task]

    AT -->|Auditor Evaluates| C[Control<br/>sn_compliance_control]

    C -->|Pass| Compliant((Compliant))
    C -->|Fail| I[Issue<br/>sn_grc_issue]

    I -->|Requires| RT[Remediation Task<br/>sn_grc_remediation_task]
    RT -->|Business Owner Fixes| I
    I -.->|Closes Gap| C

    style AE fill:#90caf9,stroke:#333,stroke-width:2px
    style AT fill:#ce93d8,stroke:#333,stroke-width:2px
    style I fill:#ef5350,stroke:#333,stroke-width:2px,color:#fff
    style RT fill:#ffcc80,stroke:#333,stroke-width:2px
    style Compliant fill:#81c784,stroke:#333
```

### A. The Audit Engagement (`sn_audit_engagement`)

An **Engagement** is the overarching container or "Project" for the audit.

- **Scenario Context:** We create a new Engagement called **"2024 Employee Security Awareness Audit."** We set a planned start date, end date, and assign a lead auditor.
- **Scoping:** Inside the Engagement, we define the scope by pulling in the specific **Entities** (our Employees), **Controls** (the training requirements), and **Risks** (phishing) that we want to test.

### B. Audit Tasks (`sn_audit_task`)

Once the Engagement is scoped, the auditors need to do the actual fieldwork. This is done using **Audit Tasks**. There are a few specialized types:

- **Activity / Control Test:** The auditor physically checks evidence.
  - _Scenario Context:_ The auditor pulls a report from the Learning Management System (LMS) and compares it to John Doe's Control record to see if he _actually_ took the training.
- **Interview / Walkthrough:** The auditor meets with a control owner to ask how the process works.
  - _Scenario Context:_ The auditor interviews the HR Director: "Walk me through the process of how a new hire is assigned this training."

### C. Issues (`sn_grc_issue`)

If an auditor finds that a Control is failing (e.g., John Doe never took his training, or the HR process is broken), they create an **Issue**.

- **Concept:** An Issue is a documented failure or gap. It negatively impacts the compliance score of that Control and the Entity.

### D. Remediation Tasks (`sn_grc_remediation_task`)

An Issue is just a statement of a problem. A **Remediation Task** is the actionable work assigned to the business to fix it.

- **Scenario Context:** The auditor assigns a Remediation Task to John Doe's manager: "Ensure John Doe completes the training by Friday." Once the manager proves this is done, the Remediation Task is closed, the Issue is resolved, and the Control becomes compliant again.

---

## 3. The Audit Lifecycle (Workflow)

An Audit Engagement follows a strict, formal state machine:

1. **Draft:** The Lead Auditor is setting up the engagement details.
2. **Scope:** Entities, Risks, and Controls are added to the engagement.
3. **Validate:** The Audit Supervisor reviews the scope to ensure everything is covered before fieldwork begins.
4. **Fieldwork:** The actual auditing happens! Auditors complete Audit Tasks, perform walkthroughs, and log Issues.
5. **Awaiting Approval:** Fieldwork is done. The Lead Auditor submits the final Audit Report for management sign-off.
6. **Follow Up:** The engagement remains here while the business works on closing the assigned Remediation Tasks.
7. **Closed:** All remediation is complete, and the audit is officially finished.

---

## 4. Enter Advanced Audit Management

Standard Audit Management is great for executing the audit. But what if you have a massive global audit team with 50 auditors, constrained budgets, and tight deadlines?

**Advanced Audit Management** integrates GRC with ServiceNow's Strategic Portfolio Management (SPM) capabilities to treat Audits like enterprise projects.

### Key Features of Advanced Audit:

- **Milestones:** Break down a 6-month Engagement into phases (e.g., "Planning Phase," "Fieldwork Phase," "Reporting Phase") and track progress against them.
- **Resource Planning:** Before the audit starts, the Lead Auditor can request 100 hours of a Junior Auditor's time and 50 hours of a Senior Auditor's time. Resource managers can approve or reject these allocations based on capacity.
- **Time Cards:** Auditors log their actual hours worked against the Engagement or specific Audit Tasks. This allows the Audit Director to see the financial cost of the audit and track Planned vs. Actual effort.
- **Observations (`sn_audit_observation`):** A lightweight finding. It's not severe enough to be a full "Issue" (control failure), but it's a recommendation for improvement (e.g., "The training video is a bit outdated").

---

## 5. Core Tables Summary

For scripting, reporting, and building dashboards, these are your go-to tables:

| Display Name         | Table Name                | Purpose                                                    |
| :------------------- | :------------------------ | :--------------------------------------------------------- |
| **Audit Engagement** | `sn_audit_engagement`     | The main audit project container.                          |
| **Audit Task**       | `sn_audit_task`           | The work assigned to auditors (Fieldwork, Control Tests).  |
| **Issue**            | `sn_grc_issue`            | A documented gap or control failure.                       |
| **Remediation Task** | `sn_grc_remediation_task` | The work assigned to the business to fix an Issue.         |
| **Observation**      | `sn_audit_observation`    | A note or recommendation for improvement (Advanced Audit). |
| **Audit Milestone**  | `sn_audit_milestone`      | Project phases for the engagement (Advanced Audit).        |

---

## 📚 Official ServiceNow Documentation Links

- [Audit Management Overview](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-audit/concept/audit-management-overview.html)
- [Create an Audit Engagement](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-audit/task/t_CreateAnAudit.html)
- [Advanced Audit Management](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-audit/concept/advanced-audit-management.html)
- [Managing GRC Issues](https://docs.servicenow.com/bundle/vancouver-governance-risk-compliance/page/product/grc-policy-and-compliance/concept/c_Issues.html)

---

## 🎯 Next Steps & Your Turn!

Congratulations! You have now walked through the entire core lifecycle of ServiceNow GRC/IRM.
You know how to:

1. Define your universe (**Entities**)
2. Set the rules (**Policy & Compliance**)
3. Identify what can go wrong (**Risk**)
4. Verify that the business is actually following the rules (**Audit**)

**Do you have any questions about how Audit Tasks relate to Controls, how Issues affect Compliance Scores, or how Resource Planning works in Advanced Audit?**

Let me know what specific areas you'd like to explore next!
