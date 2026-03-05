# Project 1: Automating the Employee GRC Lifecycle

Welcome to your first hands-on ServiceNow development project for GRC!

While ServiceNow provides robust out-of-the-box (OOTB) functionality, enterprise customers frequently need custom automations to fit their specific business processes. In this project, we will use our **"Employees as Entities"** scenario and build customizations using core ServiceNow development tools: Client Scripts, Script Includes, Business Rules, Flow Designer, and Scheduled Jobs.

---

## 🏗️ Project Architecture & Customization Map

This diagram illustrates the four custom development tasks you will implement and how they interact with the core GRC tables.

```mermaid
graph TD
    subgraph Custom Automations
        CS[Task 1: Client Script + Script Include<br/>Highlight VIP Entities]
        BR[Task 2: Business Rule<br/>Auto-close Issue on Remediation]
        FD[Task 3: Flow Designer<br/>Auto-log Phishing Risk Event]
        SJ[Task 4: Scheduled Job<br/>Compliance Chaser Emails]
    end

    CS -->|Enhances UI for| ENT[Entity Form<br/>sn_grc_profile]
    BR -->|Updates State on| ISS[Issue<br/>sn_grc_issue]
    FD -->|Creates Record in| RE[Risk Event<br/>sn_risk_advanced_risk_event]
    SJ -->|Queries & Triggers Event| C[Control<br/>sn_compliance_control]

    style CS fill:#b3e5fc,stroke:#333
    style BR fill:#b3e5fc,stroke:#333
    style FD fill:#b3e5fc,stroke:#333
    style SJ fill:#b3e5fc,stroke:#333
    style ENT fill:#81c784,stroke:#333
    style ISS fill:#ef5350,stroke:#333,color:#fff
    style RE fill:#ce93d8,stroke:#333
    style C fill:#ffcc80,stroke:#333
```

---

## 📋 Agile Sprint Board

## 🏃 Sprint 1: Custom UI and Server Scripts
| Story ID | Feature Name | State | Story Points |
| :--- | :--- | :--- | :--- |
| [STRY100001](Stories/STRY100001/index.md) | [1  Highlight VIP Employee Entities  Client Script   Script Include](Features/Task_1__Highlight_VIP_Employee_Entities__Client_Script___Script_Include.md) | ⚪ To Do | 3 |
| [STRY100002](Stories/STRY100002/index.md) | [2  Auto Close Issues  Business Rule](Features/Task_2__Auto_Close_Issues__Business_Rule.md) | ⚪ To Do | 3 |
| [STRY100003](Stories/STRY100003/index.md) | [3  Auto Log Risk Events  Flow Designer](Features/Task_3__Auto_Log_Risk_Events__Flow_Designer.md) | ⚪ To Do | 3 |
| [STRY100004](Stories/STRY100004/index.md) | [4  Compliance Chaser Emails  Scheduled Job](Features/Task_4__Compliance_Chaser_Emails__Scheduled_Job.md) | ⚪ To Do | 3 |
