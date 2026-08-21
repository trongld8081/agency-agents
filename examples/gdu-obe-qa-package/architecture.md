# Kien truc de xuat

## 1. Kieu kien truc

`[DE XUAT]` Modular monolith trong giai doan pilot, event-driven noi bo, tach worker analytics. Khong dung microservices tu dau.

Ly do:

- Giao dich OBE, diem, attainment va evidence co lien ket du lieu chat.
- Nhom phat trien ban dau chua can chi phi van hanh distributed system.
- Module boundaries va outbox events van cho phep tach service khi tai va doi ngu tang.

## 2. Stack tham chieu

| Lop | De xuat | Ghi chu |
|---|---|---|
| Web | Next.js + TypeScript | Version pin tai thoi diem scaffold |
| API | FastAPI + Pydantic | OpenAPI, validation va Python analytics |
| Database | PostgreSQL | Transaction, JSONB, row/program scope |
| Queue/cache | Redis | Background jobs; khong la source of truth |
| Worker | Celery/Dramatiq hoac equivalent | Chon mot sau benchmark nho |
| File evidence | MinIO/S3-compatible | Immutable key, checksum, retention |
| RAG | pgvector hoac vector store duoc phe duyet | Chi cho quy dinh/minh chung, khong thay DB |
| Identity | OIDC/SAML provider cua GDU | `[CAN XAC NHAN]` Google/Microsoft/Keycloak |
| Observability | OpenTelemetry + logs/metrics/traces | Shared trace_id/run_id |
| Local dev | Docker Compose | Reproducible environment |

Khong goi LLM truc tiep tu frontend. Moi model call di qua server-side AI Gateway de ap dung mask PII, prompt version, budget, schema validation va audit.

## 3. Module boundaries

```text
identity-access
master-data
obe-design
assessment-analytics
outcome-attainment
survey-qa
evidence-improvement
reporting-export
ai-gateway
audit-observability
```

Moi module so huu use cases va schema namespace logic; khong module nao duoc sua bang cua module khac bo qua service contract.

## 4. Event catalog

| Event | Producer | Consumer | Idempotency |
|---|---|---|---|
| `curriculum.published.v1` | OBE Designer | Outcomes, Evidence | curriculum_version_id |
| `assessment.blueprint.approved.v1` | OBE Designer | Exam Analytics | blueprint_version_id |
| `grades.imported.v1` | Import service | Exam, Outcomes | import_batch_id |
| `exam.analysis.completed.v1` | Exam worker | Reporting, Evidence | analysis_run_id |
| `attainment.calculated.v1` | Outcomes worker | Dashboard, Improvement | attainment_run_id |
| `survey.closed.v1` | Survey QA | Analytics, Improvement | survey_round_id |
| `evidence.approved.v1` | Evidence | Reporting | evidence_version_id |
| `improvement.overdue.v1` | Scheduler | Notification/dashboard | action_id + due_date |

Implement transactional outbox. Consumer luu processed event ID; retry exponential backoff; dead-letter queue; moi event co `event_id`, `occurred_at`, `actor_id`, `trace_id`, `schema_version`.

## 5. Permission model

- RBAC cho vai tro: system-admin, qa-admin, academic-affairs, faculty-leader, program-owner, course-owner, analyst, reviewer, approver, auditor, viewer.
- ABAC cho scope: faculty, program, cohort, term, course section.
- API kiem tra role + scope + data classification.
- Export du lieu raw can approval va ly do; moi export co watermark/audit record neu ha tang ho tro.

## 6. Data classifications

| Class | Vi du | Xu ly |
|---|---|---|
| Public | Khung nang luc da cong bo | Co the dung cho RAG da duyet |
| Internal | Ma tran CTDT, bao cao noi bo | Auth + audit |
| Confidential | Diem ca nhan, response co the tai nhan | Encrypt, least privilege, mask AI |
| Restricted | Token, secret, ho so nhay cam | Khong dua vao prompt/log |

## 7. Import pipeline

`Upload -> malware/type check -> checksum -> staging -> schema validation -> business validation -> preview -> human confirm -> commit -> reconciliation -> event`.

Moi batch co:

- original filename, checksum, uploader, source system;
- schema version, row counts, error file;
- committed_at, rollback status;
- idempotency key va lineage.

## 8. Deployment topology

### Pilot

- One private VM for app/API/worker through containers.
- Managed or dedicated PostgreSQL with daily backup.
- Private object storage.
- TLS, OIDC, VPN/IP controls as required.
- Separate dev, staging, production configurations.

### Scale

Chi tach worker/import/reporting khi metrics chung minh bottleneck. Khong tach theo cam tinh.

## 9. Recovery objectives

`[CAN XAC NHAN]` GDU phe duyet RPO/RTO. De xuat pilot: RPO <=24h, RTO <=8h; production sau pilot: RPO <=4h, RTO <=4h. Phai rehearsal restore; backup chua test khong duoc tinh la control.

