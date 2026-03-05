# 4  Compliance Chaser Emails  Scheduled Job

🔗 **Related Story:** [STRY100004](../Stories/STRY100004/index.md)

# Task: 4: Compliance Chaser Emails (Scheduled Job)


**The Requirement:** Every Monday morning, the system should find all Controls related to "Security Training" that are marked as "Non-Compliant" and trigger an event to send a reminder email to the employee.
**The Solution:** A Scheduled Script Execution.

*   **Name:** `Weekly GRC Training Chaser`
*   **Run:** `Weekly` (Day: Monday, Time: 08:00:00)
*   **Script:**
```javascript
// Ensure you have registered an Event in the Event Registry called 'grc.training.reminder'

var grControl = new GlideRecord('sn_compliance_control');
// Add query for specific Control Objective (Policy Statement) and Non-Compliant State
grControl.addQuery('policy_statement.name', 'Employees must complete annual security awareness training');
grControl.addQuery('state', 'non_compliant');
grControl.query();

while (grControl.next()) {
    // Fire the event. Passing the Control record, the owner's sys_id (parm1), and owner's email (parm2)
    gs.eventQueue(
        'grc.training.reminder',
        grControl,
        grControl.owning_user.sys_id,
        grControl.owning_user.email
    );
}

gs.info("GRC Chaser Job completed. Triggered " + grControl.getRowCount() + " reminders.");
```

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
