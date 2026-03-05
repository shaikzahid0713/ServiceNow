# 3  Auto Log Risk Events  Flow Designer

🔗 **Related Story:** [STRY100003](../Stories/STRY100003/index.md)

# Task: 3: Auto-Log Risk Events (Flow Designer)


**The Requirement:** When the Security Operations team logs an Incident with the category "Phishing" against an employee, we want Advanced Risk to automatically capture this as a Risk Event tied to that employee's Entity.
**The Solution:** A Flow in Flow Designer.

1.  **Trigger:**
    *   **Type:** Record Created
    *   **Table:** Incident `[incident]`
    *   **Condition:** `Category` `is` `Phishing` AND `Caller` `is not empty`
2.  **Action 1: Look Up Record (Find the Entity)**
    *   **Table:** Entity `[sn_grc_profile]`
    *   **Condition:** `Applies to` `is` `[Trigger->Incident->Caller]`
3.  **Action 2: Create Record (Log the Risk Event)**
    *   **Table:** Risk Event `[sn_risk_advanced_risk_event]`
    *   **Fields:**
        *   `Name`: "Auto-detected Phishing Event: " + `[Trigger->Incident->Number]`
        *   `Entity`: `[Action 1->Entity Record]`
        *   `Description`: `[Trigger->Incident->Description]`
        *   `State`: Draft

*(Coach's Note: Flow Designer is highly preferred over Business Rules for generating related records like this across different modules, as it is easier to maintain and visualize!)*

---

## Acceptance Criteria
* **GIVEN** the Developer has implemented the script,
* **WHEN** the target condition is met on the table,
* **THEN** the expected backend automation executes successfully.

## Estimation
* **Story Points:** 3
* **Estimated Time:** 2 Days

## Technical Flow Diagram
```mermaid
graph TD
    Dev([Developer]) -->|Builds Customization| Script[ServiceNow Script/Flow]
    Script -->|Executes on| DB[(Target Table)]
```
