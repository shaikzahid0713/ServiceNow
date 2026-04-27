# Glossary

Simple meanings for every hard word used in this project. If a word is not here, add it.

> **Note**: Some words have a ServiceNow-specific meaning AND a normal English meaning. Both are shown where needed.

---

## A

- **ACL (Access Control List)** — A rule in ServiceNow that answers: "Can this user do this action on this record?" Think of a bouncer at a club who checks your ticket.
- **Acceptance Criteria (AC)** — A list of things that must be true for a story to count as "done."
- **Agile** — A way of working where you do small pieces of work in short rounds instead of one giant project.
- **Attestation** — A formal written statement saying "yes, I agree" or "yes, I follow this rule." Like signing a form in school saying "I read the rules."
- **Audit** — A careful check to see if rules are being followed.
- **Auto-number** — A setting that makes ServiceNow fill in the record number for you (like COMP0001, COMP0002, ...) instead of you typing it.

## B

- **Board (of Directors)** — A small group of senior people who decide the biggest choices for a company.
- **Business Rule** — A small server-side script that runs before or after a record is saved, to check or change data.

## C

- **Citation** — A single rule inside a bigger regulation. Example: "GDPR Article 32" is one citation.
- **Client Script** — A small script that runs in the user's browser to change how a form behaves.
- **Compliance** — Following the rules and laws that apply to you.
- **Control** — A step an organization takes to stop a bad thing from happening. Example: "Password must be 12+ characters" is a control.
- **Control Objective** — A goal that many controls help reach. Example: "Protect customer data" is a control objective.

## D

- **Dashboard** — A screen that shows many numbers and charts in one place.
- **Data Policy** — A server-side rule that forces fields to be filled in before a record can be saved. Unlike UI Policies, data policies also enforce from imports and web services.
- **Department** — A team inside a company. Example: HR, Finance, Engineering.

## E

- **EEOC (Equal Employment Opportunity Commission)** — A US agency that enforces laws against workplace discrimination.
- **Employee** — A person who works for a company.
- **Escalation** — Moving a problem up to a more senior person because it is taking too long or is serious.
- **Exception** — A formally approved deviation from a rule or policy for a limited time.

## F

- **Finding** — Something wrong that an auditor noticed during an audit.
- **FLSA (Fair Labor Standards Act)** — A US law about minimum wage, overtime, and child labor.
- **Flow Designer** — A ServiceNow tool for building step-by-step automations without writing much code.
- **FMLA (Family and Medical Leave Act)** — A US law that lets employees take unpaid time off for family or medical reasons without losing their job.

## G

- **GDPR (General Data Protection Regulation)** — A European law about protecting personal data.
- **GlideAjax** — A ServiceNow way for the browser to ask the server for information without refreshing the page.
- **GlideRecord** — A ServiceNow API for reading and writing records using code.
- **GlideSystem (`gs`)** — A ServiceNow helper object that gives you things like the current user, the current time, log messages, and system properties.
- **Governance** — The rules that decide how an organization is run.
- **GRC** — Governance, Risk, and Compliance. A system that puts all three in one place.

## H

- **Hierarchy** — A tree-shape where things have parents and children. Example: Company → Department → Employee.
- **HR (Human Resources)** — The team that handles employees: hiring, paying, training, and letting them go.
- **HR-GRC** — Applying GRC ideas (governance, risk, compliance) to the HR world.

## I

- **Import Set** — A ServiceNow feature to load many records at once from a file (like CSV).
- **Inherent Risk** — How bad a risk is **before** any controls are applied.
- **Investigation** — A careful look into a possible problem (like a harassment claim).
- **Issue** — A problem that needs to be fixed. In GRC, an issue often comes from an audit finding or a compliance gap.
- **ISO 27001** — A worldwide standard for managing information security.

## K

- **KRI (Key Risk Indicator)** — A number that warns you when a risk is getting worse. Like the fuel gauge in a car warning you that fuel is low.

## L

- **Labor Law** — Laws about work: pay, safety, hours, leave, firing, etc.

## M

- **Manager** — An employee who is the boss of other employees.
- **Mitigate** — To make something less bad. Mitigating a risk means adding controls to reduce it.

## N

- **Notification** — An email (or other message) that ServiceNow sends automatically when something happens.

## O

- **Onboarding** — The process of adding a new employee: paperwork, training, access, equipment.
- **Offboarding** — The process of removing an employee who is leaving: taking back access, final pay, exit interview.

## P

- **PCM (Policy & Compliance Management)** — The GRC module that handles policies, controls, and attestations.
- **PDI (Personal Developer Instance)** — Your own free ServiceNow playground for learning.
- **Policy** — A written rule that members of an organization must follow.
- **Position** — A job slot. A position is the "chair"; an employee is the person "in the chair."

## R

- **Record** — One row of data in a ServiceNow table.
- **Record Number** — The short ID of a record, like `COMP0001`.
- **Reference Field** — A field that points to another record in another table (like a hyperlink inside a database).
- **Remediation** — Fixing what is broken.
- **Residual Risk** — How bad a risk is **after** controls are applied. The risk that is left over.
- **Risk** — Something that could go wrong.
- **Risk Appetite** — How much risk an organization is willing to accept.
- **Risk Event** — A time when a risk actually happened.
- **Risk Register** — The master list of all risks an organization is tracking.
- **Role** — A label on a user that gives them powers. Example: `admin`, `itil`, `sn_org_grc.manager`.

## S

- **Scheduled Job** — A script that ServiceNow runs automatically on a schedule (like every night at 2 AM).
- **Scope (application scope)** — A boundary in ServiceNow. "Global scope" is the default; "scoped apps" are isolated.
- **Script Include** — A reusable server-side script. Other scripts can call its functions.
- **SOC 2** — A standard for how service companies protect customer data.
- **State (of a record)** — Where a record is in its lifecycle, like "Draft", "Active", "Closed."
- **Story** — A single unit of work with a clear goal, acceptance criteria, and tests. Like one level in a video game.
- **Subsidiary** — A company that is owned by another company (the parent).
- **System Property** — A configuration value stored in the `sys_properties` table, used so you don't hard-code values in scripts.

## T

- **Table** — A data container in ServiceNow. Think of it like a spreadsheet: rows (records) and columns (fields).
- **Test** — A step that checks if something works as expected.
- **Three Lines of Defense** — A GRC model: 1st line = operations (they take risks), 2nd line = risk/compliance teams (they oversee), 3rd line = internal audit (they check both).
- **Transform Map** — A ServiceNow setting that tells an import "how to convert columns from the CSV into fields in the real table."

## U

- **UI Action** — A button, link, or menu item on a form or list.
- **UI Policy** — A rule that changes how a form behaves (show/hide fields, make mandatory, read-only) based on conditions.
- **Update Set** — A package that holds all your changes so you can move them to another ServiceNow instance.

## W

- **WFH (Work From Home)** — Working from home instead of the office.
- **Workpaper** — A supporting document an auditor creates to show the work they did.
