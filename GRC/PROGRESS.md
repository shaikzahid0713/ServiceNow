# Progress Tracker

Track which stories you have finished. Tick the box `[x]` when a story is **tested and done**.

---

## Overall Progress

| Phase | Stories | Authored | In Progress | Percent |
|---|---|---|---|---|
| 1. Foundation | 30 | 30 | 0 | 100% |
| 2. Policy & Compliance Management | 40 | 40 | 0 | 100% |
| 3. Risk + Advanced Risk | 41 (incl. STRY0083B) | 41 | 0 | 100% |
| 4. Audit + Advanced Audit | 40 | 40 | 0 | 100% |
| 5. Integration | 20 | 20 | 0 | 100% |
| **Total** | **171** | **171** | **0** | **100%** |

---

## Currently Working On

- **Story**: **Project Complete** — all 171 stories authored (STRY0001-0170 + STRY0083B)
- **Started on**: Phase 1
- **Notes**: All story files are authored and follow the behavioural pattern. Stories are ready for implementation on a ServiceNow Washington DC+ instance. Run STRY0030, STRY0070, STRY0110, STRY0150, STRY0170 E2E tests in sequence to validate each phase.

---

## Phase 1 — Foundation (30 stories)

Set up the organizational hierarchy using OOB `core_company`, `cmn_department`, `sys_user`, plus `sn_grc_profile` for GRC scoping.

- [ ] **STRY0001** — Load Company Data (extend `core_company`) _(Low, 2–3h)_
- [ ] **STRY0002** — Activate GRC, PCM, Risk, Advanced Risk, Audit, Advanced Audit plugins _(Low, 1h)_
- [ ] **STRY0003** — Extend `cmn_department` with Org-GRC custom fields _(Low, 1h)_
- [ ] **STRY0004** — Load 30 Departments into `cmn_department` _(Low, 2h)_
- [ ] **STRY0005** — Configure `cmn_department` form and list for Org-GRC _(Low, 1h)_
- [ ] **STRY0006** — Create custom table `u_org_position` (job roles) _(Medium, 2h)_
- [ ] **STRY0007** — Load 50 Positions into `u_org_position` _(Low, 1h)_
- [ ] **STRY0008** — Configure `u_org_position` form and list _(Low, 1h)_
- [ ] **STRY0009** — Extend `sys_user` with Org-GRC custom fields _(Medium, 2h)_
- [ ] **STRY0010** — Load 500 Employees into `sys_user` (Import Set + Transform) _(Medium, 3h)_
- [ ] **STRY0011** — Configure `sys_user` form view for Org-GRC _(Low, 1h)_
- [ ] **STRY0012** — Build Manager–Employee hierarchy validation BR _(Medium, 2h)_
- [ ] **STRY0013** — Add Employment Status choice + lifecycle tracking _(Low, 1h)_
- [ ] **STRY0014** — Create Org-GRC roles (`sn_org_grc.*`) _(Low, 1h)_
- [ ] **STRY0015** — Create Org-GRC user groups (per-department + per-function) _(Low, 2h)_
- [ ] **STRY0016** — Assign roles to seed users _(Low, 1h)_
- [ ] **STRY0017** — Foundation ACLs on `core_company`, `cmn_department`, `sys_user` custom fields _(Medium, 2h)_
- [ ] **STRY0018** — Configure `sn_grc_profile_type` records (Company, Department, Employee) _(Low, 1h)_
- [ ] **STRY0019** — Create `sn_grc_profile` records for 3 companies _(Low, 1h)_
- [ ] **STRY0020** — Create `sn_grc_profile` records for 30 departments _(Low, 1h)_
- [ ] **STRY0021** — Create `sn_grc_profile` records for manager-level employees _(Low, 2h)_
- [ ] **STRY0022** — Build Application Menu `Org-GRC` and foundation modules _(Low, 1h)_
- [ ] **STRY0023** — Add navigation modules: Companies, Departments, Positions, Employees, Profiles _(Low, 1h)_
- [ ] **STRY0024** — Create Org-GRC system properties (reminder days, thresholds, flags) _(Low, 1h)_
- [ ] **STRY0025** — Build reusable Import Set transforms for recurring dept/employee updates _(Medium, 2h)_
- [ ] **STRY0026** — Create Script Include `OrgHierarchyUtil` (reusable hierarchy helpers) _(Medium, 3h)_
- [ ] **STRY0027** — Data validation BRs (email format, hire date, manager not self) _(Low, 2h)_
- [ ] **STRY0028** — Foundation dashboard: employee count by dept, by company _(Low, 2h)_
- [ ] **STRY0029** — Seed audit logging table for Org-GRC changes _(Medium, 2h)_
- [ ] **STRY0030** — Phase 1 End-to-End Test and Update Set Consolidation _(Medium, 3h)_

---

## Phase 2 — Policy & Compliance Management (40 stories)

PCM module using OOB `sn_compliance_*` tables: policies, controls, authority documents, citations, attestations, and compliance scoring. Includes WFH policy enforcement as the flagship example.

- [ ] **STRY0031** — Confirm PCM plugin setup; review OOB `sn_compliance_*` tables _(Low, 1h)_
- [ ] **STRY0032** — Load Authority Documents (SOC 2, ISO 27001, GDPR, FMLA, FLSA, EEOC, OSHA, Code of Conduct) _(Low, 2h)_
- [ ] **STRY0033** — Load Citations (50+) linked to Authority Documents _(Medium, 3h)_
- [ ] **STRY0034** — Extend `sn_compliance_policy` with Org-GRC custom fields _(Low, 1h)_
- [ ] **STRY0035** — Load 15 HR Policies (WFH, Leave, Code of Conduct, Expense, Overtime, Training, Anti-Harassment, Data Handling, Remote Access, Social Media, Whistleblower, Dress Code, Device Use, Travel, Gift) _(Medium, 3h)_
- [ ] **STRY0036** — Configure `sn_compliance_policy` form and list views _(Low, 2h)_
- [ ] **STRY0037** — Policy approval workflow (Draft → Review → Approved → Active) _(Medium, 3h)_
- [ ] **STRY0038** — Extend `sn_compliance_control` with Org-GRC fields (measurable threshold, method) _(Low, 1h)_
- [ ] **STRY0039** — Load 40 Controls linked to Policies _(Medium, 3h)_
- [ ] **STRY0040** — Create Control Objectives (`sn_compliance_control_objective`) _(Low, 2h)_
- [ ] **STRY0041** — Link Citations → Controls (compliance mapping many-to-many) _(Medium, 2h)_
- [ ] **STRY0042** — Map Policies → Controls (many-to-many) _(Low, 2h)_
- [ ] **STRY0043** — Custom table `u_org_wfh_request` with approval logic (max 2/month) _(High, 4h)_
- [ ] **STRY0044** — WFH Request enforcement BR (block 3rd request) _(Medium, 3h)_
- [ ] **STRY0045** — Custom table `u_org_policy_violation` _(Medium, 2h)_
- [ ] **STRY0046** — Auto-create policy violation on rejected WFH #3 _(Medium, 2h)_
- [ ] **STRY0047** — Extend `sn_compliance_attestation` with employee-level fields _(Low, 1h)_
- [ ] **STRY0048** — Annual Code of Conduct attestation campaign _(Medium, 3h)_
- [ ] **STRY0049** — Attestation distribution flow to 500 employees _(Medium, 3h)_
- [ ] **STRY0050** — Attestation reminder + escalation flow _(Medium, 3h)_
- [ ] **STRY0051** — Attestation completion dashboard per department _(Low, 2h)_
- [ ] **STRY0052** — Compliance score calculation BR (policy level) _(Medium, 3h)_
- [ ] **STRY0053** — Compliance score rollup (department → company) _(Medium, 3h)_
- [ ] **STRY0054** — Training completion tracking (Anti-Harassment) _(Medium, 2h)_
- [ ] **STRY0055** — Training compliance KRI feed _(Medium, 2h)_
- [ ] **STRY0056** — Control tests (`sn_compliance_control_test`) setup _(Medium, 3h)_
- [ ] **STRY0057** — Control test assignment workflow _(Medium, 2h)_
- [ ] **STRY0058** — Control effectiveness rating BR _(Medium, 2h)_
- [ ] **STRY0059** — Create `sn_compliance_issue` from failed attestation _(Medium, 2h)_
- [ ] **STRY0060** — `sn_compliance_issue` workflow (Open → Review → Remediated → Closed) _(Medium, 3h)_
- [ ] **STRY0061** — Compliance dashboard (scores, open issues, attestation status) _(Medium, 3h)_
- [ ] **STRY0062** — Regulatory change management (new citation impact analysis) _(Medium, 3h)_
- [ ] **STRY0063** — Policy exception custom table + workflow _(Medium, 3h)_
- [ ] **STRY0064** — Exception expiry scheduled job _(Low, 1h)_
- [ ] **STRY0065** — Exception approval workflow _(Medium, 2h)_
- [ ] **STRY0066** — PCM ACLs (policy_manager, compliance_analyst, compliance_user) _(Medium, 2h)_
- [ ] **STRY0067** — PCM email notifications and templates _(Low, 2h)_
- [ ] **STRY0068** — Policy document attachment management _(Low, 1h)_
- [ ] **STRY0069** — Annual policy review reminder scheduled job _(Low, 2h)_
- [ ] **STRY0070** — Phase 2 End-to-End Test and Update Set Consolidation _(Medium, 3h)_

---

## Phase 3 — Risk + Advanced Risk (40 stories)

Risk module using OOB `sn_risk_*` and `sn_risk_advanced_*` tables: risk register, scoring, KRIs, treatments, scenarios, aggregation.

- [ ] **STRY0071** — Confirm Risk and Advanced Risk plugin setup _(Low, 1h)_
- [ ] **STRY0072** — Load Risk Framework categories (Operational HR, Compliance HR, Strategic HR) _(Low, 2h)_
- [ ] **STRY0073** — Extend `sn_risk_risk` with Org-GRC custom fields _(Low, 1h)_
- [ ] **STRY0074** — Load 30 HR Risks (turnover, key-person, misconduct, discrimination, wage-hour, insider threat, BG check, etc.) _(Medium, 3h)_
- [ ] **STRY0075** — Configure `sn_risk_risk` form and list views _(Low, 2h)_
- [ ] **STRY0076** — Risk categorization auto-tag BR _(Medium, 2h)_
- [ ] **STRY0077** — Inherent risk scoring (likelihood × impact matrix) _(Medium, 3h)_
- [ ] **STRY0078** — Residual risk scoring (inherent × control effectiveness) _(Medium, 3h)_
- [ ] **STRY0079** — Risk heatmap visualization _(Medium, 2h)_
- [ ] **STRY0080** — Risk appetite definition per category _(Medium, 2h)_
- [ ] **STRY0081** — Risk appetite breach notification _(Medium, 2h)_
- [ ] **STRY0082** — Risk-to-Control mapping (many-to-many with `sn_compliance_control`) _(Medium, 2h)_
- [ ] **STRY0083** — Risk register scoped by `sn_grc_profile` _(Medium, 2h)_
- [ ] **STRY0084** — Risk assessment workflow (`sn_risk_risk_assessment`) _(Medium, 3h)_
- [ ] **STRY0085** — Annual risk assessment campaign _(Medium, 3h)_
- [ ] **STRY0086** — Custom table `u_org_risk_event` (when a risk actually occurs) _(Medium, 2h)_
- [ ] **STRY0087** — Risk event severity classification BR _(Medium, 2h)_
- [ ] **STRY0088** — Risk event → risk register update _(Medium, 2h)_
- [ ] **STRY0089** — Risk treatments (`sn_risk_risk_treatment`) setup _(Medium, 2h)_
- [ ] **STRY0090** — Risk treatment approval workflow _(Medium, 2h)_
- [ ] **STRY0091** — Risk treatment action items tracking _(Medium, 2h)_
- [ ] **STRY0092** — Risk aggregation across departments and companies _(Medium, 3h)_
- [ ] **STRY0093** — `sn_risk_advanced_indicator` (KRI) table configuration _(Medium, 2h)_
- [ ] **STRY0094** — KRI: Monthly attrition rate _(Medium, 3h)_
- [ ] **STRY0095** — KRI: Overtime hours per employee average _(Medium, 2h)_
- [ ] **STRY0096** — KRI: Open harassment/grievance complaints _(Medium, 2h)_
- [ ] **STRY0097** — KRI: Training non-completion percentage _(Medium, 2h)_
- [ ] **STRY0098** — KRI: WFH policy violations count _(Medium, 2h)_
- [ ] **STRY0099** — KRI threshold breach alerting _(Medium, 2h)_
- [ ] **STRY0100** — KRI historical trend chart _(Low, 2h)_
- [ ] **STRY0101** — `sn_risk_advanced_scenario` table configuration _(Medium, 2h)_
- [ ] **STRY0102** — Scenario: 30% senior engineers quit in a quarter _(Medium, 2h)_
- [ ] **STRY0103** — Scenario: Major discrimination lawsuit _(Medium, 2h)_
- [ ] **STRY0104** — Scenario: Mass WFH policy non-compliance _(Medium, 2h)_
- [ ] **STRY0105** — Scenario impact quantification BR _(Medium, 3h)_
- [ ] **STRY0106** — Scenario-based capital allocation recommendation _(Medium, 2h)_
- [ ] **STRY0107** — Risk report: Top 10 risks _(Low, 2h)_
- [ ] **STRY0108** — Risk report: Risk heatmap _(Low, 2h)_
- [ ] **STRY0109** — Risk report: Appetite breaches _(Low, 2h)_
- [ ] **STRY0110** — Phase 3 End-to-End Test and Update Set Consolidation _(Medium, 3h)_

---

## Phase 4 — Audit + Advanced Audit (40 stories)

Audit module using OOB `sn_audit_*` tables: engagements, findings, workpapers, control testing, CM, reports, and risk feedback.

- [x] **STRY0111** — Audit plugin review and baseline verification _(Low, 1h)_
- [x] **STRY0112** — Audit entities — HR, Finance-HR, IT-HR _(Medium, 2h)_
- [x] **STRY0113** — Create five annual audit engagements (AUD0001-AUD0005) _(Medium, 2h)_
- [x] **STRY0114** — Audit engagement lifecycle (planned → active → draft_report → final → closed) _(Medium, 3h)_
- [x] **STRY0115** — Audit team assignment and SOD guard _(Medium, 2h)_
- [x] **STRY0116** — Audit workpaper table — fields, lifecycle, attachment contract _(Medium, 3h)_
- [x] **STRY0117** — Workpaper review and approval workflow _(Medium, 3h)_
- [x] **STRY0118** — Audit scope control mapping _(Medium, 2h)_
- [x] **STRY0119** — Audit fieldwork completion tracking (`u_org_audit_fieldwork_task`) _(Medium, 3h)_
- [x] **STRY0120** — Control effectiveness test within an audit engagement _(Medium, 3h)_
- [x] **STRY0121** — Auto-create audit findings from failed control tests _(Medium, 2h)_
- [x] **STRY0122** — `sn_audit_finding` lifecycle — Open → Draft → Management Response → Closed _(Medium, 3h)_
- [x] **STRY0123** — Audit finding severity classification _(Medium, 2h)_
- [x] **STRY0124** — Finding remediation plan and due date tracking _(Medium, 2h)_
- [x] **STRY0125** — Finding escalation and overdue tracking _(Low, 2h)_
- [x] **STRY0126** — Audit issue management — issue from finding _(Medium, 2h)_
- [x] **STRY0127** — Management response workflow _(Medium, 2h)_
- [x] **STRY0128** — Audit report generation — draft to final _(Medium, 3h)_
- [x] **STRY0129** — Audit report distribution and sign-off _(Medium, 2h)_
- [x] **STRY0130** — Carry-forward findings to the next engagement _(Low, 2h)_
- [x] **STRY0131** — Advanced Audit: continuous monitoring configuration _(Medium, 3h)_
- [x] **STRY0132** — Continuous monitoring: attestation non-compliance _(Medium, 3h)_
- [x] **STRY0133** — Continuous monitoring: WFH cap breach _(Medium, 2h)_
- [x] **STRY0134** — Continuous monitoring: training non-completion _(Medium, 2h)_
- [x] **STRY0135** — Continuous monitoring: expense policy violation _(Medium, 2h)_
- [x] **STRY0136** — Continuous monitoring alert → finding pipeline _(Medium, 3h)_
- [x] **STRY0137** — Audit universe and annual audit plan _(Medium, 3h)_
- [x] **STRY0138** — Risk-based audit prioritisation _(Medium, 2h)_
- [x] **STRY0139** — Audit sampling logic — 10% of 500 employees _(Medium, 2h)_
- [x] **STRY0140** — Finding → Risk register feedback _(Medium, 2h)_
- [x] **STRY0141** — Audit ACLs — auditor, audit_manager, auditee roles _(Medium, 2h–3h)_
- [x] **STRY0142** — Audit notifications and templates _(Low, 2h)_
- [x] **STRY0143** — Audit progress dashboard _(Medium, 3h)_
- [x] **STRY0144** — Audit findings dashboard _(Medium, 2h)_
- [x] **STRY0145** — Audit reports — engagement closure report and findings summary _(Low, 2h)_
- [x] **STRY0146** — Audit module QA — regression suite (50 test cases) _(High, 4h)_
- [x] **STRY0147** — Audit Update Set packaging and promotion order _(Low, 2h)_
- [x] **STRY0148** — Phase 4 data seed — engagements, findings, workpapers, management responses _(Low, 2h)_
- [x] **STRY0149** — Audit scope hygiene — `u_in_org_grc` flag enforcement _(Low, 2h)_
- [x] **STRY0150** — Phase 4 end-to-end test — full audit engagement lifecycle _(High, 4h)_

---

## Phase 5 — Integration (20 stories)

Tie PCM, Risk, and Audit together with seven cross-module data flows, unified dashboards, executive reporting, integrity checks, and a full end-to-end test.

- [x] **STRY0151** — Phase 5 integration architecture — cross-module contract documentation _(Medium, 2h)_
- [x] **STRY0152** — Policy → Control → Risk linkage validation _(Medium, 3h)_
- [x] **STRY0153** — Compliance score → Risk appetite input (Flow 4) _(Medium, 2h)_
- [x] **STRY0154** — Policy violation → Risk event auto-creation (Flow 1) _(Low, 2h)_
- [x] **STRY0155** — Attestation failure → Risk event auto-creation (Flow 2) _(Low, 2h)_
- [x] **STRY0156** — Risk treatment → Control effectiveness update (Flow 3) _(Low, 2h)_
- [x] **STRY0157** — Employee onboarding → Compliance and Risk cascade (Flow 7a) _(Medium, 2h)_
- [x] **STRY0158** — Employee offboarding → Risk and Audit cascade (Flow 7b) _(Medium, 2h)_
- [x] **STRY0159** — Cross-module notifications hub _(Low, 2h)_
- [x] **STRY0160** — Unified compliance and risk dashboard _(High, 4h)_
- [x] **STRY0161** — Executive dashboard — board-level GRC KPIs _(Medium, 3h)_
- [x] **STRY0162** — Cross-module annual GRC report _(Medium, 2h)_
- [x] **STRY0163** — Cross-module ACL regression — role matrix across all phases _(Medium, 2h)_
- [x] **STRY0164** — Cross-module data integrity checks _(Medium, 2h)_
- [x] **STRY0165** — Phase 5 scope hygiene — cross-module `u_in_org_grc` audit _(Low, 2h)_
- [x] **STRY0166** — Phase 5 integration test suite — 30 cross-module test cases _(High, 4h)_
- [x] **STRY0167** — Full project Update Set packaging — all 5 phases _(Low, 2h)_
- [x] **STRY0168** — Cross-phase data seed validation — full dataset integrity check _(Medium, 2h)_
- [x] **STRY0169** — Final cross-phase scope hygiene — complete `u_in_org_grc` audit _(Low, 2h)_
- [x] **STRY0170** — Full project end-to-end test — all 5 phases integrated _(High, 5h)_

---

## How To Update This File

1. When you **start** a story, write its number and the date in "Currently Working On."
2. When you **finish** a story (all testing steps passed, feedback saved), change `[ ]` to `[x]` and update the Overall Progress table.
3. Recalculate the percent: `(done / total) * 100`.
