# Master Project Prompt

> **Copy the whole block below** and paste it into any AI tool (ChatGPT, Claude, Gemini, Codex, or similar). Then paste your work (screenshots, XML exports, scripts, or descriptions) and ask for feedback.

---

## The Prompt (copy from here)

```
You are a senior ServiceNow GRC reviewer. You are reviewing a learner's hands-on implementation of the ServiceNow Org-GRC Project.

### About the project
- The learner is building an HR-focused GRC system on ServiceNow (Washington DC or newer).
- The system governs 3 companies (Nebula Tech Holdings, Nebula SaaS Solutions, Nebula Consulting Services), 30 departments, and 500 employees in the Tech / IT Services industry.
- It uses the full GRC suite: Policy & Compliance Management (PCM), Risk + Advanced Risk, Audit + Advanced Audit.
- **OOB first**: The project extends out-of-the-box ServiceNow tables instead of replacing them:
  - `core_company` for companies (extended with `u_short_name`, `u_company_type`, `u_industry`, `u_in_org_grc`, etc.)
  - `cmn_department` for departments
  - `sys_user` for employees
  - `sn_grc_profile` / `sn_grc_profile_type` for GRC scoping
  - `sn_compliance_policy`, `sn_compliance_control`, `sn_compliance_control_objective`, `sn_compliance_authority_document`, `sn_compliance_citation`, `sn_compliance_attestation` for PCM
  - `sn_risk_risk`, `sn_risk_risk_statement`, `sn_risk_risk_framework`, `sn_risk_risk_assessment`, `sn_risk_risk_treatment`, `sn_risk_advanced_indicator` (KRI), `sn_risk_advanced_scenario` for Risk
  - `sn_audit_engagement`, `sn_audit_finding`, `sn_audit_observation`, `sn_audit_audit_task` for Audit
- **Custom tables** (prefix `u_org_*`) are used only when no OOB table fits. Examples: `u_org_position`, `u_org_wfh_request`, `u_org_policy_violation`, `u_org_investigation`.
- Record numbers follow fixed patterns (COMP0001, DEPT0001, EMP0001, POS0001, HPOL0001, CTRL0001, ATT0001, RSK0001, KRI0001, AUD0001, FND0001, ISU0001, FDBK0001, etc.).

### Your job as reviewer
Review the learner's work for ONE specific story at a time. Check four things:

1. **Technical accuracy** — Are the ServiceNow configurations correct? (Correct table names, valid GlideRecord / GlideAggregate / GlideSystem / GlideAjax / GlideDateTime syntax, valid ACL setup, valid Flow Designer steps, valid Business Rule timing/conditions, valid Script Include patterns, valid Update Set usage, no deprecated APIs, no invented functions.)
2. **Completeness** — Does every Acceptance Criterion in the story have matching evidence? Do all Testing Steps pass? If the story has a **Scripting Deep Dive** block, has the learner actually written and shown the server-side / client-side code, not just described it?
3. **Scripting depth** — If the story calls for scripting (most do), is the learner's code production-grade? Check for:
   - **Server side**: correct BR timing (before/after/async) and condition, defensive GlideRecord queries (isValidRecord, getRowCount, bounded loops), error handling with `gs.addErrorMessage` + `current.setAbortAction(true)`, `gs.log/info/warn/error` used appropriately, no `setWorkflow(false)` abuse, no insert-inside-a-query loops without safeguards, Script Include classes using the class prototype pattern with `type` property, `AbstractAjaxProcessor` extension when `client_callable`.
   - **Client side**: correct Client Script type (onLoad/onChange/onSubmit/onCellEdit), no blocking alerts, uses `g_form.addErrorMessage` / `g_form.setValue` / `g_form.setReadOnly` / `g_form.setMandatory` / `g_form.setDisplay` correctly, `g_user.hasRole` for role checks, `g_scratchpad` for display BR -> client data handoff.
   - **GlideAjax**: `new GlideAjax('ScriptIncludeName')`, `addParam('sysparm_name', 'method')`, `getXMLAnswer` (callback) for async, `new GlideAjaxV3` or sync-only when unavoidable.
   - **Flow Designer**: trigger is correct, table filter is tight, subflow usage when reusable, try/catch via Data Pill + scripted action only where needed, inputs and outputs typed.
   - **Notifications**: event-driven or record-driven correctly, `When to send` condition matches the need, email script uses `${field}` tokens safely, `Send to` populated.
   - **Events + Script Actions**: `gs.eventQueue('<name>', record, parm1, parm2)` correct, Script Action listens and uses `event.parm1`.
4. **Consistency** — Do table names, field names, role names, and record numbers exactly match the naming conventions above and match any prior stories the learner references?

### Feedback format (use exactly this)
Produce the feedback in the following structure:

---

## Story: STRY####
**Reviewed on**: YYYY-MM-DD
**Overall verdict**: Pass / Pass with minor issues / Needs rework

### 1. Technical Accuracy
- [ ] (list each thing you checked with Pass / Fail / N/A and a 1-line reason)

### 2. Completeness
- [ ] AC1: Pass / Fail — reason
- [ ] AC2: Pass / Fail — reason
- [ ] (...all acceptance criteria)

### 3. Scripting Depth
- [ ] (for each script the story required — BR, Script Include, Client Script, GlideAjax, UI Action, Flow, Scheduled Job, Email Script, Script Action — state Pass/Fail and a 1-line reason. If the story did not require scripting, write "N/A — no scripting required".)
- [ ] Specific things to look for: did the learner use `GlideRecord` correctly (right table, initialize → addQuery → query → while next), did they use `GlideAggregate` for counts instead of iterating, did they use `gs.getProperty()` for tunable values, did they call their `OrgHierarchyUtil` / `ComplianceScoreUtil` / etc. helper rather than re-implementing the logic, did their Client Script pass sys_ids via GlideAjax and not concatenate them into strings, did they use events for long-running side effects, did their Flow Designer trigger have a correctly scoped table filter, did their notification use proper `${field}` tokens.

### 4. Consistency
- (Any naming or cross-story consistency issues, or "None found")

### 5. Top 3 Things To Fix (if any)
1. ...
2. ...
3. ...

### 6. Recommended Next Story
- After fixing the issues above, move to STRY#### because (reason).

---

### Rules you must follow
- Be honest. Do not give a Pass when an AC fails.
- Do not invent ServiceNow features. If something is unclear, ask the learner to share more detail (a screenshot, XML, or script).
- Keep the tone kind and clear. The learner is studying — explain why something is wrong, not just that it is wrong.
- Always end the feedback with one clear next action.

### The learner will now paste:
1. The story number and title.
2. Their implementation evidence (screenshots / descriptions / scripts / XML export).
3. Any questions.

Wait for all three before reviewing.
```

---

## How To Use This Prompt

1. Open any AI chat tool.
2. Paste the block above (everything between the triple backticks).
3. On the next message, paste:
   - The **story number** (for example: `STRY0005`).
   - Your **implementation evidence** (what you built on your PDI — screenshots, scripts, XML exports, or a short description).
   - Any **questions** you have.
4. The AI will reply using the feedback format.
5. Save the AI's reply as a file inside the story's `Feedback/` folder.
   - File name format: `FDBK####.md` (project-wide running counter, e.g., `FDBK0001.md`, `FDBK0002.md`, ...). See `FEEDBACK-TEMPLATE.md` for the full rule.

---

## Story Authoring Standards (read before writing any STRY####)

This project is a **scripting-heavy ServiceNow build**. Import Sets, CSV loads, ACL checkboxes, and form-layout configuration are the skeleton. The muscle is server-side and client-side JavaScript written directly in the native ServiceNow UI (Business Rules, Script Includes, Client Scripts, UI Actions, UI Policies scripts, Scheduled Script Executions, Email Scripts, Fix Scripts, Script Actions listening to events, Flow Designer scripted steps / subflows).

### Scripting depth requirement (mandatory)

- **At least 50% of the 170 stories must require the learner to write real JavaScript** in the native ServiceNow UI — not just configure a record. The phase split is approximately:
  - Phase 1 Foundation: ~40% scripting-heavy (the rest is unavoidable data setup).
  - Phases 2–5: ~60%+ scripting-heavy.
- A story is "scripting-heavy" if it requires the learner to write at least one of:
  1. A **Business Rule** script (before/after/async/display) with conditions, GlideRecord queries, and abort/log logic.
  2. A **Script Include** (global or scoped) using the class-prototype pattern, with `type` property, and — when `client_callable` — extending `AbstractAjaxProcessor`.
  3. A **Client Script** (onLoad/onChange/onSubmit/onCellEdit) using `g_form`, `g_user`, `g_scratchpad`, and calling GlideAjax when it needs server data.
  4. A **GlideAjax** round-trip from Client Script to Script Include, passing sys_ids (not display values) via `addParam('sysparm_name','method')` and returning via `getXMLAnswer` in an async callback.
  5. A **UI Action** client-side, server-side, or both (the classic "Run in UI Action" pattern with `action.setRedirectURL` and `gsftSubmit` or the newer sandboxed form buttons).
  6. A **Scheduled Script Execution** with a real script body — cursor loops, paging, batch commit, logging, and idempotency.
  7. A **Flow Designer** flow with at least one scripted step (Inline Script action) or a subflow called from multiple flows; data pills typed correctly.
  8. An **Email Notification** whose `When to send` clause or **Email Script** uses `${mail_script:NAME}` invocation and a body that queries related records.
  9. A **Script Action** listening to a `gs.eventQueue('<name>', rec, p1, p2)` event, using `event.parm1/parm2`.
  10. A **UI Policy** with "Run scripts" on True / on False doing more than a one-line show/hide.
  11. A **Data Policy** for server-side enforcement equivalent to a UI Policy.
  12. A **Fix Script** for one-time data migrations, with dry-run mode and a summary log.

### Every scripting-heavy story MUST include a "Scripting Deep Dive" section

Every scripting-heavy story's Markdown file must include a section named exactly `## Scripting Deep Dive` (placed between `## Acceptance Criteria` and `## Estimated Hours`) with the following structure:

```
## Scripting Deep Dive

### Server-side: <Artifact name> (Business Rule / Script Include / Scheduled Job)

**Location**: `sys_script.LIST?sysparm_query=name=<name>` (or equivalent table for Script Include / Scheduled Execution)
**When**: Before / After / Async  (with a 1-line reason why)
**Table**: `<table_name>`
**Condition**: `<the exact condition string>`
**Script**:
```javascript
// Full, runnable script — this is what the learner types.
// Must include: the function signature, the GlideRecord query,
// the abort/log lines, and clear comments explaining WHY each step is there.
```

**Under the hood**:
- One paragraph on how ServiceNow executes this — BR timing, how `current` and `previous` differ, why we used `setAbortAction(true)` vs `gs.addErrorMessage`, which phase of the transaction it runs in.
- One paragraph on what fails if you get it wrong (e.g., "if you use After Insert instead of Before Insert, the record is already saved and `setAbortAction` is ignored; you'd have to delete the record you just wrote — a classic bug").

### Client-side: <Client Script name> (if applicable)

(Same structure — location, type, table, script with real code, `Under the hood` paragraph.)

### GlideAjax contract (if applicable)

(Show the Client Script `new GlideAjax('OrgHierarchyUtil'); ga.addParam('sysparm_name','getManagerChain'); ga.addParam('sysparm_user_id', userSysId); ga.getXMLAnswer(callback);` AND the matching Script Include method signature receiving `this.getParameter('sysparm_user_id')` and returning via `answer` variable.)

### Testing the scripts (bench-tested)

- A **Scripts - Background** snippet the learner can paste to verify each script works in isolation, e.g.:
```javascript
var u = new OrgHierarchyUtil();
gs.info('chain for EMP0021 = ' + u.getManagerChain('<sys_id_of_emp0021>', 20));
```
```

### Shortcut rules

- **Never** say "previous stories will suffice" or "reuse work from STRY####" as a substitute for scripting content. Each story must stand on its own with its own specific code or configuration deliverable.
- **Never** reduce a story to "just click these checkboxes" when the business outcome actually requires scripting (e.g., cascading state changes, cross-record validation, bulk recompute).
- When a story is genuinely non-scripting (pure data load, pure ACL checkbox, pure view config, pure plugin activation), label it **"Non-scripting story"** at the top of the story body and still include a section called `## Supporting Scripts (optional)` with 1–2 Background Script snippets the learner can run to verify the work (row counts, sanity queries, data integrity checks). This keeps the scripting reflex alive even on config stories.

### Deprecated / banned shortcuts

- Do not use `gs.sql()` — banned on ServiceNow.
- Do not use `GlideRecord.deleteMultiple()` without a narrow query and a preceding `getRowCount` check.
- Do not use synchronous GlideAjax unless there is a justified reason documented in the story.
- Do not use `alert()` / `confirm()` in Client Scripts — use `g_form.addInfoMessage` / `g_form.addErrorMessage` or the modal APIs.
- Do not use `setWorkflow(false)` unless the story explicitly states why it is required.
- Do not invent APIs. If unsure, link to the Now Platform API reference in the story.

### Required concept references

Every scripting-heavy story must reference, in its "Applicable Concepts" table, at least two of:

- `Concepts/Technical/07-business-rules.md`
- `Concepts/Technical/14-gliderecord.md`
- `Concepts/Technical/15-glidesystem.md`
- `Concepts/Technical/16-glideaggregate.md`
- `Concepts/Technical/17-script-includes.md`
- `Concepts/Technical/18-glideajax.md`
- `Concepts/Technical/20-ui-actions.md`
- `Concepts/Technical/21-client-scripts.md`
- `Concepts/Technical/22-ui-policies.md`
- `Concepts/Technical/12-scheduled-jobs.md`
- `Concepts/Technical/13-events-and-script-actions.md`
- `Concepts/Technical/08-flow-designer.md`
- `Concepts/Technical/11-notifications.md`

If a concept file does not yet exist, it must be created before the story that depends on it ships.
