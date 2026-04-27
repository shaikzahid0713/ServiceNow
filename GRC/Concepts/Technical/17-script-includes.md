# Technical Concept 17: Script Includes

> **Goal of this concept**: After reading this, you will know what a **Script Include** is, why reusable server-side code matters, and how this project uses Script Includes for KRI calculations, sampling logic, and hierarchy resolution.

---

## The Big Idea (In One Sentence)

A **Script Include** is a reusable library of server-side JavaScript functions that any other script (Business Rule, Scheduled Job, REST call, etc.) can call by name.

> **Reusable** = write the logic once, call it from many places. If the logic changes, fix it in one place only.
> **Library** = a collection of related functions grouped together.

---

## Picture 1 — Without vs. With Script Include

**ASCII diagram**:

```text
  WITHOUT Script Include (bad):
  +------------------+    +------------------+    +------------------+
  | Business Rule A  |    | Business Rule B  |    | Scheduled Job C  |
  | (copy of logic)  |    | (copy of logic)  |    | (copy of logic)  |
  +------------------+    +------------------+    +------------------+
     if logic changes --> must fix in 3 places = bugs likely

  WITH Script Include (good):
  +------------------+    +------------------+    +------------------+
  | Business Rule A  |    | Business Rule B  |    | Scheduled Job C  |
  | calls: MyUtil.fn |    | calls: MyUtil.fn |    | calls: MyUtil.fn |
  +------------------+    +------------------+    +------------------+
             \                    |                    /
              +-----> Script Include: MyUtil <---------+
                      (logic lives here ONCE)
     if logic changes --> fix in 1 place = correct everywhere
```

---

## Picture 2 — Script Include Structure

**Mermaid diagram**:

```mermaid
classDiagram
    class OrgGrcKriAttritionRate {
        +calculate(companySysId, asOfDate)
        +backfill(companySysId, startDate, endDate)
        -_getActiveCount(companySysId, date)
        -_getTerminatedCount(companySysId, monthStart, monthEnd)
    }
```

**ASCII diagram**:

```text
  Script Include: OrgGrcKriAttritionRate
  +--------------------------------------------------+
  | Type: Class (extends AbstractAjaxProcessor       |
  |        OR plain Class-based)                     |
  |                                                  |
  | Public methods (callers can use these):          |
  |   calculate(companySysId, asOfDate)  --> number  |
  |   backfill(companySysId, start, end) --> void    |
  |                                                  |
  | Private helpers (internal only):                 |
  |   _getActiveCount(...)    --> number             |
  |   _getTerminatedCount(...)  --> number           |
  +--------------------------------------------------+

  Caller (Scheduled Job):
    var si = new OrgGrcKriAttritionRate();
    var value = si.calculate(companySysId, gs.nowDateTime());
```

---

## How To Call a Script Include

```text
  Step 1: Create the Script Include in ServiceNow
          (System Definition → Script Includes → New)

  Step 2: Give it a name, e.g. OrgHierarchyUtil

  Step 3: Write the class body:
    var OrgHierarchyUtil = Class.create();
    OrgHierarchyUtil.prototype = {
        initialize: function() {},

        getProfileForGroup: function(groupSysId) {
            // ... logic ...
            return profileSysId;
        },

        type: 'OrgHierarchyUtil'
    };

  Step 4: Call it from anywhere:
    var util = new OrgHierarchyUtil();
    var profileId = util.getProfileForGroup(groupSysId);
```

---

## Important: Client Callable vs. Server Only

| Setting | Who can call it | When to use |
|---|---|---|
| **Client callable = false** (default) | Server scripts only | Business Rules, Scheduled Jobs, Flows |
| **Client callable = true** | Browser (via GlideAjax) | Client Scripts that need server data |

Most Script Includes in this project are **server-only** (not client callable).

---

## This Project's Key Script Includes

| Name | Purpose | Used by |
|---|---|---|
| `OrgHierarchyUtil` | Resolve department/company hierarchy | STRY0026 |
| `OrgGrcKriAttritionRate` | Calculate monthly attrition KRI | STRY0094 |
| `OrgGrcKriWfhViolations` | Calculate WFH violation KRI | STRY0098 |
| `OrgGrcAuditSampling` | Reproducible seeded random sampling | STRY0139 |
| `OrgGrcRiskScoring` | Residual risk score formula | STRY0078 |

---

## What To Remember

1. A Script Include is a **reusable server-side library** — write once, call anywhere.
2. Always use a **class structure** so callers instantiate it with `new`.
3. Public methods start with a lowercase letter. Private helpers start with `_`.
4. Use `Client callable = true` ONLY when a Client Script (browser) needs to call it via GlideAjax.
5. Script Includes make code **testable** — you can call one function and verify it independently.

---

## Where This Concept Is Used

See `CONCEPT-STORY-MAP.md` → rows `Technical/08-script-includes.md` and `Technical/17-script-includes.md`. Used in 22+ stories across Phases 1–4 for reusable calculation, hierarchy, and sampling logic.

---

## Want To Test Yourself?

Go to `Interview-Questions/Technical-Interview-Questions.md` → section **17. Script Includes** for questions with answers.
