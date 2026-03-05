# 2  Auto Close Issues  Business Rule

🔗 **Related Story:** [STRY100002](../Stories/STRY100002/index.md)

# Task: 2: Auto-Close Issues (Business Rule)


**The Requirement:** When an Auditor logs an Issue (`sn_grc_issue`), they assign a Remediation Task (`sn_grc_remediation_task`) to the manager. Currently, when the manager closes the task, the Auditor has to manually close the Issue. We want to automate this.
**The Solution:** An `after update` Business Rule on the Remediation Task table.

*   **Table:** Remediation Task `[sn_grc_remediation_task]`
*   **When:** `After`
*   **Update:** `true` (Checked)
*   **Condition:** `State` `Changes to` `Closed Complete`
*   **Script:**
```javascript
(function executeRule(current, previous /*null when async*/) {

    // Check if the Remediation Task has a parent Issue
    if (!current.issue.nil()) {
        var grIssue = new GlideRecord('sn_grc_issue');
        if (grIssue.get(current.issue)) {
            // Set Issue state to Closed (assuming state value for Closed is 3)
            grIssue.state = 3;
            grIssue.work_notes = "Issue automatically closed because the related Remediation Task was completed by " + current.sys_updated_by;
            grIssue.update();
        }
    }

})(current, previous);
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
