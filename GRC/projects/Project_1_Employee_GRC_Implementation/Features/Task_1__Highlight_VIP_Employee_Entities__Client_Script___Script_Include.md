# 1  Highlight VIP Employee Entities  Client Script   Script Include

🔗 **Related Story:** [STRY100001](../Stories/STRY100001/index.md)

# Task: 1: Highlight VIP Employee Entities (Client Script + Script Include)


**The Requirement:** When a Risk Manager views an Entity (`sn_grc_profile`) that belongs to an Executive (VIP User), they need a visual warning so they know the stakes are higher.
**The Solution:** We will write a Script Include (GlideAjax) to check the target user's VIP status, and an onLoad Client Script to display an error message at the top of the form.

### 1A. The Script Include (Server-Side)
*   **Name:** `GRCEntityUtils`
*   **Client Callable:** `true` (Checked)
*   **Script:**
```javascript
var GRCEntityUtils = Class.create();
GRCEntityUtils.prototype = Object.extendsObject(AbstractAjaxProcessor, {

    checkVIPStatus: function() {
        var profileId = this.getParameter('sysparm_profile_id');
        var grProfile = new GlideRecord('sn_grc_profile');

        if (grProfile.get(profileId)) {
            // The 'applies_to' field holds the sys_id of the actual record (e.g., sys_user)
            var grUser = new GlideRecord(grProfile.table);
            if (grUser.get(grProfile.applies_to) && grProfile.table == 'sys_user') {
                return grUser.vip.toString(); // Returns 'true' or 'false'
            }
        }
        return 'false';
    },

    type: 'GRCEntityUtils'
});
```

### 1B. The Client Script (Client-Side)
*   **Table:** Entity `[sn_grc_profile]`
*   **Type:** `onLoad`
*   **Script:**
```javascript
function onLoad() {
    var profileId = g_form.getUniqueValue();
    var tableName = g_form.getValue('table');

    // Only run this if the entity is based on the User table
    if (tableName === 'sys_user') {
        var ga = new GlideAjax('GRCEntityUtils');
        ga.addParam('sysparm_name', 'checkVIPStatus');
        ga.addParam('sysparm_profile_id', profileId);
        ga.getXMLAnswer(function(answer) {
            if (answer === 'true') {
                g_form.addErrorMessage('🚨 WARNING: This Entity represents a VIP Employee. Additional risk oversight required.');
            }
        });
    }
}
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
