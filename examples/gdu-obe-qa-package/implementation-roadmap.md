# Roadmap trien khai 24 tuan

## Team toi thieu

- Product owner GDU: 0.5 FTE.
- OBE/QA lead: 1.
- Examination/statistics lead: 1.
- Technical lead: 1.
- Backend/data engineer: 2.
- Frontend engineer: 1-2.
- QA automation: 1.
- DevOps/security: 0.5-1.
- Faculty/program pilot representatives: part-time.

Neu khong co product owner va data owner co quyen ra quyet dinh, dung du an; them developer khong giai quyet duoc mo ho nghiep vu.

## Phase 0 - Discovery va gate (Tuan 1-3)

- Chon CTDT/hoc ky pilot.
- Inventory nguon, file, quy trinh, bieu mau va chu du lieu.
- Data profiling tren ban sao da an danh.
- Chot data dictionary, formulas, roles, scopes, retention.
- Threat model va Plan-First Gate.

Exit: G0, G1 PASS.

## Phase 1 - Foundation (Tuan 4-6)

- Monorepo, CI, dev/staging.
- OIDC, RBAC/ABAC, audit, secrets.
- Master data va import framework.
- Observability, backup va test fixtures.

Exit: permission negative tests va restore smoke test PASS.

## Phase 2 - OBE Designer (Tuan 7-9)

- Versioned PEO/PLO/CLO/course.
- Mapping editor, coverage checks, approval workflow.
- Diff va export.
- User acceptance voi program pilot.

Exit: mot CTDT duoc nhap, review va publish trong staging.

## Phase 3 - Exam Analytics (Tuan 10-13)

- Import score/item responses.
- Formula registry, pho diem va item metrics.
- Golden dataset reconciliation.
- Review workflow va export.

Exit: G3 PASS; khong co mismatch khong giai thich.

## Phase 4 - Outcomes Analytics (Tuan 14-17)

- Versioned attainment rules.
- Calculation runs, lock, lineage va drill-down.
- Parallel run voi file GDU hien tai.
- Improvement action creation.

Exit: business owner accepts parallel-run results.

## Phase 5 - Survey + Evidence (Tuan 18-20)

- Survey registry/import/analysis.
- AI theme with citations and approval.
- Evidence catalog, checksum, gap and CAPA.

Exit: QA office accepts end-to-end evidence chain.

## Phase 6 - Hardening va pilot (Tuan 21-24)

- Performance, accessibility, security and failure tests.
- Training, SOP, support and incident runbooks.
- Backup/restore/rollback rehearsal.
- Pilot, defect burn-down, go/no-go.

Exit: G4-G7 approved.

## Backlog uu tien

### Must

- Master data/versioning, RBAC/ABAC, audit.
- Safe import/reconciliation.
- OBE mapping and workflow.
- Exam metrics with golden tests.
- Attainment with lineage.
- Survey/evidence/improvement core.
- Export and operational monitoring.

### Should

- RAG search over approved policies/evidence.
- AI mapping suggestions and narrative drafts.
- Scheduled reminders and overdue events.
- Cross-period comparison.

### Won't in pilot

- Automatic grading.
- Automatic approval/publishing.
- Predictive student risk model.
- Microservices/Kubernetes unless infrastructure mandates it.
- Direct write-back to authoritative SIS before parallel run succeeds.

