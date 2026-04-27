# Feedback Template

Every feedback file must follow this exact shape. The AI reviewer creates the file using the format below. The learner saves it inside the story's `Feedback/` folder.

---

## File Naming Rule

```
FDBK####.md
```

- `FDBK####` = auto-number for each feedback record, just like ServiceNow numbers its records (example: `FDBK0001`, `FDBK0002`).
- Numbering is **project-wide**: the 17th piece of feedback anywhere in the project is `FDBK0017`, even if it is the first feedback for a given story.
- If you need to revise a piece of feedback, append `-v2`, `-v3`, etc. (example: `FDBK0017-v2.md`).

Example full path:

```
Stories/STRY0005-create-company-table/Feedback/FDBK0005.md
```

---

## File Content (template)

```markdown
# Feedback: STRY####  — <Short Story Title>

**Reviewed on**: YYYY-MM-DD
**Reviewer**: <AI name, e.g., ChatGPT / Claude / Codex>
**Overall verdict**: Pass / Pass with minor issues / Needs rework

---

## 1. Technical Accuracy

| # | Check | Result | Notes |
|---|---|---|---|
| 1 | OOB tables used where possible (`core_company`, `cmn_department`, `sys_user`, `sn_compliance_*`, `sn_risk_*`, `sn_audit_*`); custom `u_org_*` only when no OOB fit | Pass / Fail | ... |
| 2 | Auto-number prefix correct (COMP / DEPT / EMP / POS / HPOL / RSK / AUD / FND / etc.) | Pass / Fail | ... |
| 3 | Fields have correct data types (String, Reference, Choice, etc.) | Pass / Fail | ... |
| 4 | ACLs use valid operation + role syntax | Pass / Fail | ... |
| 5 | Any scripts use valid APIs (GlideRecord, GlideSystem, GlideAjax, etc.) | Pass / Fail | ... |
| 6 | (add more rows as needed) | | |

---

## 2. Completeness — Acceptance Criteria

| AC # | Result | Evidence Seen | Missing Evidence |
|---|---|---|---|
| AC1 | Pass / Fail | ... | ... |
| AC2 | Pass / Fail | ... | ... |
| AC3 | Pass / Fail | ... | ... |
| ... | | | |

---

## 3. Consistency

- Naming conventions match the project rules: Yes / No — reason.
- Record numbers match project prefixes: Yes / No — reason.
- Cross-references to earlier stories are correct: Yes / No — reason.
- Terms used match the `GLOSSARY.md`: Yes / No — reason.

---

## 4. Top 3 Things To Fix

1. ...
2. ...
3. ...

(If everything is correct: write "None — great work!")

---

## 5. Recommended Next Story

- **Next**: STRY####
- **Why**: ...
```

---

## Rules For The Reviewer AI

1. **Never mark a story as Pass if any Acceptance Criterion has failed.**
2. If evidence is missing, mark the check **Fail** and explain what evidence is needed.
3. Keep language simple and kind. This is a learning project.
4. End every feedback file with ONE clear next action.
5. Do not invent ServiceNow features or APIs. If unsure, write "Need more detail from learner."

---

## Rules For The Learner

1. Always save feedback inside the story's `Feedback/` folder.
2. Fix all "Needs rework" items before starting the next story.
3. If you disagree with the AI's feedback, write a short note at the bottom of the file explaining why and move on.
4. Keep old feedback files. They are your learning history.
