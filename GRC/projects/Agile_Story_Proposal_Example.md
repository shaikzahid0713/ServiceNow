# Agile Project Management Tracking Proposal

This document outlines the proposed Agile structure for tracking your ServiceNow GRC implementation. It includes an example of a refactored Feature file (Story format), how the master Index board will look, and the Daily Standup tracking log.

---

## 1. Example Feature File (e.g., `Features/F_001_Cascading_Ownership_Transfer.md`)

```yaml
---
Story: STRY001001
Feature: F-001
State: 🟡 In Progress
Sprint: Sprint 1 (Foundation)
Story Points: 5
Assignee: Developer
---
```

# STRY001001: Cascading Ownership Transfer on Entity Retirement

## 📖 User Story
**As a** GRC Administrator,
**I want** Entities to automatically reassign their related active Controls and Risks when retired,
**So that** we do not end up with orphaned compliance records that degrade our risk posture.

## ⚙️ Technical Details
* **Tables Involved:** `sn_grc_profile`, `sn_compliance_control`, `sn_risk_risk`, `sn_grc_issue`, `sys_user`
* **Developer Challenge:** Prevent infinite loops if the manager is also retired. Handle the edge case where the user has no manager by falling back to a default GRC Admin group.

## 🧪 Test Execution Plan (Acceptance Criteria)

| Test Case ID | Tester Persona | Test Steps | Expected Result | Execution Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-001** | `sn_grc.admin` | 1. Impersonate GRC Admin.<br>2. Open an active Entity with a valid Manager.<br>3. Change Entity state to "Retired". | Related Controls, Risks, and Issues are automatically reassigned to the Manager. A work note is added stating: *"Auto-reassigned due to Entity retirement."* | [ ] Pass<br>[ ] Fail<br>[ ] Untested |
| **TC-002** | `sn_grc.admin` | 1. Open an active Entity with NO Manager assigned in `sys_user`.<br>2. Change Entity state to "Retired". | Records are reassigned to the "GRC Administrators" fallback group to prevent orphaned records. | [ ] Pass<br>[ ] Fail<br>[ ] Untested |
| **TC-003** | `sn_grc.admin` | 1. Open an active Entity where the Manager's user record is inactive/retired.<br>2. Change Entity state to "Retired". | Automation bypasses the inactive manager and routes to the fallback "GRC Administrators" group. | [ ] Pass<br>[ ] Fail<br>[ ] Untested |

## ⏱️ Estimation
* **Story Points:** 5
* **Estimated Time:** 3 Days

## 🏗️ Architecture & Data Flow
```mermaid
graph TD
    Actor(["GRC Administrator"]) -->|Retires| ENT[sn_grc_profile]
    ENT -.->|Trigger BR| BR{Has Active Manager?}
    BR -->|Yes| MGR[Assign to Manager]
    BR -->|No| FLB[Assign to GRC Admins Group]
    MGR -.-> UPD[Update sn_compliance_control & sn_risk_risk]
    FLB -.-> UPD
```

---

## 2. Example Sprint Board (To be injected into `index.md`)

## 🏃 Sprint 1: Foundation & Scoping
**Goal:** Set up core platform entities, ownership routing, and baseline GRC automation.
**Total Points:** 25 | **Completed:** 0

| Story | Feature | State | Points |
| :--- | :--- | :--- | :--- |
| [STRY001001](Features/F_001_Cascading_Ownership_Transfer.md) | Cascading Ownership Transfer on Entity Retirement | 🟡 In Progress | 5 |
| [STRY001002](Features/F_002_Cross_Entity_Type_Deduplication.md) | Cross-Entity Type Deduplication & Prioritization | ⚪ To Do | 8 |
| [STRY001003](Features/F_003_Temporary_Leave_Suspension.md) | Temporary Leave (FMLA) Entity Suspension State | ⚪ To Do | 3 |

---

## 3. Example Project Activities Log (`Project_Activities.md`)

# 📝 Project Standup & Retrospective Log

### Date: YYYY-MM-DD
* **What I did yesterday:** Reviewed the OOB M2M architecture for Policies and Control Objectives.
* **What I am doing today:** Building the Business Rule for STRY001001 (Cascading Ownership).
* **Blockers:** Trying to figure out the best way to query `sn_compliance_control` without causing a massive performance hit when retiring an Entity with 500 controls. *(Logged as Question for Architect).*
