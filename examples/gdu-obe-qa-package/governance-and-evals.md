# Governance, evaluation and release gates

## 1. Human approval matrix

| Action | Agent may draft | Agent may execute | Human owner |
|---|---:|---:|---|
| De xuat CLO/PLO mapping | Yes | No | Program owner |
| Import preview | Yes | Yes in staging | Data steward |
| Commit score batch | No | Only after approval token | Examination owner |
| Calculate attainment | Yes | Yes on approved rules | QA/Academic owner validates |
| Sua diem authoritative | No | No | Existing authorized process |
| Publish report | Yes | No | Authorized leader |
| Close improvement action | Yes | No | Action owner + reviewer |
| Delete evidence | No | No by default | Records owner |

## 2. Agent contracts

Moi agent trien khai phai co:

- `id`, `version`, owner va business purpose;
- input/output JSON schema;
- allowed/disallowed tools;
- data classification ceiling;
- maximum turns/retries/time/cost;
- approval conditions;
- audit and evidence requirements;
- fallback: primary -> narrowed -> deterministic/rule-based -> human.

## 3. Test pyramid

### Deterministic analytics

- Formula unit tests with hand-calculated fixtures.
- Property tests: bounds, monotonicity where applicable, empty/missing behavior.
- Golden dataset cross-check against independent R/Python/approved spreadsheet.
- Mutation tests for critical formulas if feasible.

### Application

- API contract and schema tests.
- Database migration and rollback tests.
- RBAC/ABAC negative tests.
- Import idempotency and partial failure tests.
- Concurrency: duplicate approval, simultaneous import, locked run.
- Backup/restore rehearsal.

### AI/RAG

Minimum 20 cases per changed agent/prompt before pilot; recommended production set >=100 cases across:

- grounded extraction;
- missing evidence -> `NEED_MORE_INFO`;
- prompt injection in uploaded documents;
- Vietnamese academic terminology;
- conflicting sources;
- PII leakage attempts;
- schema compliance;
- hallucinated citations;
- overconfident recommendations.

## 4. Release gates

| Gate | Pass condition |
|---|---|
| G0 Spec | Plan-First >=95 and no blocking assumption |
| G1 Data | Data dictionary, sample and owner approved |
| G2 Security | Threat model, RBAC tests, secret/PII checks pass |
| G3 Analytics | Golden dataset reconciliation passes |
| G4 UX | Critical workflows pass with target users |
| G5 Operations | Monitoring, backup, restore, rollback pass |
| G6 Pilot | Parallel run accepted by business owners |
| G7 Production | Release decision signed and evidence archived |

## 5. Metrics

- Import acceptance/error/duplicate rates.
- Time from upload to reconciled dataset.
- Formula reconciliation variance.
- Percentage indicators with complete lineage.
- AI groundedness, schema compliance and human acceptance rate.
- Number of privacy/permission violations: target 0.
- Improvement actions on time and effectiveness-reviewed.
- User task completion time and support incidents.

## 6. Logging rules

- No raw student name/email/phone in application or model logs.
- Log record IDs, pseudonyms, hashes and reason codes.
- Model logs include prompt version, model, tool calls, evidence IDs, result status and approval decision.
- Retention period is `[CAN XAC NHAN]`; apply legal/records policy, not developer preference.

## 7. Threat scenarios to test

1. Uploaded Excel formula injection.
2. Prompt injection embedded in evidence PDF.
3. User changes program ID in URL/API.
4. Replay of approval token.
5. Duplicate import after timeout.
6. Evidence file replaced after approval.
7. AI invents regulation/source.
8. Small-group dashboard re-identifies a learner.
9. Export exceeds requester's scope.
10. Compromised worker attempts to read secrets.

