# Technical Interview Questions

All interview questions for ServiceNow platform concepts. Grouped by concept. Each section matches one file in `Concepts/Technical/`.

> **How to use this file**: After reading a concept, jump to its section here and try to answer the questions yourself. Then check the provided answer.

---

## Table of Contents

1. [Platform Basics](#01-platform-basics) _(to be added)_
2. [Tables and Fields](#02-tables-and-fields)
3. [Forms and Views](#03-forms-and-views) _(to be added)_
4. [Lists and Filters](#04-lists-and-filters) _(to be added)_
5. [Application Menus and Modules](#05-application-menus-and-modules) _(to be added)_
6. [System Properties](#06-system-properties) _(to be added)_
7. [Business Rules](#07-business-rules) _(to be added)_
8. [Script Includes](#08-script-includes) _(to be added)_
9. [Client Scripts](#09-client-scripts) _(to be added)_
10. [UI Policies](#10-ui-policies) _(to be added)_
11. [UI Actions](#11-ui-actions) _(to be added)_
12. [Data Policies](#12-data-policies) _(to be added)_
13. [View Rules](#13-view-rules) _(to be added)_
14. [GlideRecord](#14-gliderecord) _(to be added)_
15. [GlideSystem](#15-glidesystem) _(to be added)_
16. [GlideAjax](#16-glideajax) _(to be added)_
17. [Reports and Dashboards](#17-reports-and-dashboards) _(to be added)_
18. [Performance Analytics Basics](#18-performance-analytics-basics) _(to be added)_
19. [ACLs and Security](#19-acls-and-security) _(to be added)_
20. [Notifications](#20-notifications) _(to be added)_
21. [Events](#21-events) _(to be added)_
22. [Scheduled Jobs](#22-scheduled-jobs) _(to be added)_
23. [Roles and Groups](#23-roles-and-groups) _(to be added)_
24. [User Criteria](#24-user-criteria) _(to be added)_
25. [Import Sets and Transform Maps](#25-import-sets-and-transform-maps) _(to be added)_
26. [Update Sets](#26-update-sets) _(to be added)_
27. [Email Templates](#27-email-templates) _(to be added)_
28. [Flow Designer](#28-flow-designer) _(to be added)_
29. [Choice Lists](#29-choice-lists) _(to be added)_
30. [Number Maintenance](#30-number-maintenance) _(to be added)_

---

## 02. Tables and Fields

_Concept file:_ `Concepts/Technical/02-tables-and-fields.md`

---

**Q1. In plain English, what is a ServiceNow table?**

**A.** A table is like a spreadsheet inside ServiceNow. Each row is one record (for example, one employee), and each column is one field (for example, the employee's email). Every ServiceNow feature — forms, lists, reports, ACLs — sits on top of a table.

---

**Q2. Name five system fields that ServiceNow adds to every table automatically.**

**A.** `sys_id`, `sys_created_on`, `sys_created_by`, `sys_updated_on`, `sys_updated_by`. (A sixth one is `sys_mod_count`.) You do not create these — ServiceNow adds them for you when the table is created.

---

**Q3. What is the `sys_id`, and why is it important?**

**A.** The `sys_id` is a unique 32-character code that identifies one record. Think of it as a fingerprint — no two records in the whole instance share the same `sys_id`. It is important because **reference fields store the sys_id** of the record they point to, and **every URL to a record** uses the sys_id.

---

**Q4. What is the difference between a String field and a Choice field?**

**A.** A **String** field accepts any short text the user types. A **Choice** field forces the user to pick a value from a fixed, predefined list (stored in the `sys_choice` table). Use Choice when the valid values are small and known (like "Active" / "Inactive").

---

**Q5. What is a Reference field? Give an HR-GRC example.**

**A.** A Reference field holds the `sys_id` of a record in another table — it is like a hyperlink between records. Example: the `department` field on `u_org_employee` is a Reference to `u_org_department`. Alice's employee record has `department = <sys_id of DEPT0005>`, which points to the HR department record.

---

**Q6. Why does this project use the prefix `u_org_` for all custom tables?**

**A.** Two reasons: (1) `u_` tells everyone "this table was made by a customer, not by ServiceNow out-of-box," and (2) `org_` is a project-wide tag so every table in this project is easy to find. Without this rule, it would be hard to tell your tables apart from the OOB (out-of-box) tables.

---

**Q7. How does ServiceNow generate a number like `EMP0001` for a new employee record?**

**A.** ServiceNow uses a record in the `sys_number` table for each auto-numbered table. That record stores three things: the prefix (`EMP`), the next number to use (starts at `1`), and the padding (how many zeroes to pad with, e.g. `4` → `EMP0001`). When a new record is inserted, ServiceNow reads `sys_number`, fills the `number` field on the new record, and bumps the counter by 1.

---

**Q8. Which field type should I use to store "2 days of Work From Home allowed per month"?**

**A.** An **Integer** field. The value is a whole number (2). Avoid String so you can do math and filtering on it later.

---

**Q9. When should I use Date vs Date/Time?**

**A.** Use **Date** when the time is irrelevant (for example, "policy effective date"). Use **Date/Time** when you need the exact moment (for example, "attestation completed at"). Date/Time stores UTC internally and displays in the user's time zone.

---

**Q10. What is a "reference qualifier"?**

**A.** A reference qualifier is an extra filter placed on a Reference field that limits which records appear in the picker. Example: on `u_org_employee.department`, a reference qualifier `company=javascript:current.company` shows only departments of the employee's company — not all 30.

---

**Q11. Can a field be both mandatory and read-only at the same time? When would that happen?**

**A.** Yes. A common case: a field is **mandatory** so the record cannot be saved without a value, but ServiceNow fills the value automatically (via a Business Rule or Default Value), so the user sees it as **read-only**. Example: the `number` field on any auto-numbered table — mandatory, but you do not type it.

---

**Q12. Where in ServiceNow do you go to create a new table?**

**A.** Navigate to **System Definition → Tables** (or use the Tables & Columns UI at **System Definition → Tables & Columns**, or the Studio/Scripting IDE). Click **New**, fill in Label and Name (ServiceNow suggests `u_<label>`), and optionally pick a parent table to extend.

---

**Q13. What does "extending a table" mean?**

**A.** Extending means your new table inherits all the fields of a parent table and adds its own. Example: extending `task` gives you all fields like `state`, `assigned_to`, `short_description`, `comments` for free. In this project, most operational tables (engagements, findings, issues) extend `task` because they behave like work items.

---

**Q14. What happens if I delete a field that is referenced by a Business Rule script?**

**A.** The Business Rule script will fail at runtime with something like `Cannot read property 'getValue' of undefined` or a field-not-found error. Always search the instance (System Definition → Scripts Background or the Schema Map) for references before deleting a field. Best practice: mark the field **inactive** for a release cycle before deleting.

---

**Q15. How many records can a ServiceNow table hold?**

**A.** There is no hard practical limit for typical GRC use — tables hold millions of rows — but **performance** suffers if you do not index properly or if queries are poorly written. Always add indexes on fields that appear in filters (like `state`, `active`, `company`). Tables with >10 million rows may need archiving or partitioning.

---

**Q16. What are the ways to add data to a table?**

**A.** Five common ways:
1. **Manually** via a form (one record at a time).
2. **Import Set** from a CSV/Excel file (many at once).
3. **REST/SOAP API** from another system.
4. **GlideRecord in script** (programmatic).
5. **Update Set** (records copied from another instance).

---

## 03. Forms and Views

_Concept file:_ `Concepts/Technical/03-forms-and-views.md`

_(Questions for this section will be added when the concept file is written.)_

---

> **More sections will be added as concept files are created. This file grows together with the `Concepts/Technical/` folder.**
