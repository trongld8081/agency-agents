# Bo prompt build theo giai do

Chay tung prompt trong Claude Code. Sau cac gate 2, 5, 7 va 9, chay prompt Antigravity review doc lap.

## PROMPT 01 - Inspect va source register

```text
Activate agents-orchestrator, product-manager, workflow-architect and data-privacy-officer.

GOAL: Lap inventory workspace va source register, khong sua code.

READ:
- examples/gdu-obe-qa-package/**
- all supplied GDU schemas, samples, policies and templates
- existing repository instructions

WORK:
1. Inventory files, current architecture and existing changes.
2. Register every source with owner, version, date, classification and locator.
3. Map current workflows, authoritative systems and approval points.
4. Profile only approved anonymized samples; never print raw PII.
5. Produce contradiction and missing-evidence logs.

CREATE:
- docs/discovery/source-register.md
- docs/discovery/current-state-workflows.md
- docs/discovery/data-inventory.md
- docs/discovery/gaps-and-questions.md

VERIFY: every material claim has a source locator. Return NEED_MORE_INFO for unsupported rules.
STOP: do not scaffold or code.
```

## PROMPT 02 - Product spec va Plan-First Gate

```text
Activate product-manager, workflow-architect, statistician, compliance-auditor and reality-checker.

PRECONDITION: PROMPT 01 artifacts exist.

WORK:
1. Define users, jobs, workflows, error paths, Must/Should/Won't scope.
2. Specify authoritative data, formulas, thresholds, exclusions and approvals.
3. Define measurable acceptance criteria and golden datasets.
4. Score Plan-First Gate out of 100.

CREATE:
- docs/spec/product-requirements.md
- docs/spec/business-rules.md
- docs/spec/acceptance-criteria.md
- docs/spec/plan-first-gate.md

DECISION:
- If score <95, output NO-GO and blocking questions.
- Do not continue to scaffold.
```

## ANTIGRAVITY REVIEW A - Spec

```text
Use agency-workflow-architect, agency-statistician, agency-compliance-auditor and agency-reality-checker.
Independently review docs/discovery and docs/spec. Do not edit code.
Find unsupported formulas, missing edge cases, privacy risks, untestable criteria and contradictions.
Save PASS/CONDITIONAL PASS/FAIL with evidence to docs/qa/antigravity-spec-review.md.
Default to FAIL when evidence is missing.
```

## PROMPT 03 - Architecture va contracts

```text
Activate multi-agent-systems-architect, workflow-architect, database-reliability-engineer, data-engineer and data-privacy-officer.

PRECONDITION: Plan-First >=95 and human approval recorded.

WORK:
1. Create modular-monolith architecture and ADRs.
2. Define module, API, event and data contracts.
3. Define RBAC/ABAC, threat model, audit and AI Gateway.
4. Define import idempotency, rollback, lineage, backup and recovery.
5. Define agent contracts and approval queue.

CREATE:
- docs/architecture/system.md
- docs/architecture/data-model.md
- docs/architecture/api-contracts.md
- docs/architecture/event-catalog.md
- docs/architecture/security-threat-model.md
- docs/architecture/agent-contracts.md
- docs/decisions/ADR-*.md

VERIFY: schemas parse; event consumers have idempotency and failure path; every agent has least privilege.
```

## PROMPT 04 - Scaffold

```text
Activate agents-orchestrator and code-reviewer.

PRECONDITION: Architecture review PASS.

PLAN -> EDIT -> VERIFY -> REPORT.

Scaffold only:
- apps/web
- apps/api
- workers/analytics
- packages/contracts
- packages/formulas
- infra/compose
- tests/fixtures
- evals

Add formatter, linter, typecheck, unit test, integration test, build and CI commands.
Add .env.example without secrets. Add migrations for identity/master-data/audit only.
Do not implement business modules yet.

VERIFY all clean-install commands and report exact outputs.
```

## PROMPT 05 - Vertical slice foundation

```text
Build Phase 0 only: OIDC adapter, RBAC/ABAC, audit, master data, safe import staging and reconciliation.

Required error scenarios:
1. out-of-scope program access;
2. duplicate import/retry after timeout;
3. malformed row and partial failure;
4. unauthorized export.

Run lint, typecheck, unit, integration, permission and migration tests.
Delegate code review to code-reviewer and evidence collection to evidence-collector.
Do not start OBE Designer until all foundation acceptance criteria PASS.
```

## ANTIGRAVITY REVIEW B - Foundation

```text
Use agency-data-privacy-officer, agency-test-automation-engineer, agency-evidence-collector and agency-reality-checker.
Review and test Phase 0 independently. Verify API authorization, not only UI visibility.
Test duplicate import, malformed files, PII logs, export scope and audit completeness.
Save evidence and release decision to docs/qa/foundation-review.md.
```

## PROMPT 06 - OBE Designer slice

```text
Build only OBE Designer from approved spec:
- versioned PEO/PLO/CLO/course;
- mapping and coverage rules;
- draft-review-approve-publish;
- version diff and export;
- AI suggestions only through AI Gateway, always needs approval.

Create deterministic validation services and tests for orphan mappings, invalid weights,
cross-version references, unauthorized approval and attempts to edit published records.
Run full regression and collect evidence.
```

## PROMPT 07 - Exam Analytics slice

```text
Activate statistician, data-engineer, data-visualization-engineer, test-automation-engineer and evidence-collector.

Build safe result/item import, formula registry, distribution and item analytics.
Implement formulas as pure versioned functions. Never ask an LLM to calculate metrics.

For every formula:
- unit fixture with hand-calculated expected result;
- empty/missing/small-sample behavior;
- independent golden-dataset comparison;
- metadata and limitation output.

Do not label discrimination or reliability as validity. Run reconciliation and full regression.
```

## ANTIGRAVITY REVIEW C - Analytics

```text
Use agency-statistician, agency-evidence-collector and agency-reality-checker.
Recalculate a stratified sample independently from source fixtures.
Attempt to break formulas with missing, all-correct, all-wrong, zero-variance,
small-n, duplicate and cross-version inputs.
FAIL if any dashboard number lacks formula version and lineage.
```

## PROMPT 08 - Outcomes, Survey and Evidence slices

```text
Build three bounded slices sequentially; gate each before the next:

A. Outcomes Analytics:
- approved attainment rule versions;
- locked calculation runs;
- PLO drill-down and improvement link;
- parallel-run comparison.

B. Survey QA:
- versioned instruments and rounds;
- response import, missing/reliability analysis;
- AI themes with anonymized evidence locators and approval.

C. Evidence & Improvement:
- evidence metadata/checksum/gap;
- CAPA, owner, due date, KPI and effectiveness review;
- no closure without evidence and approvals.

Run full regression after each slice. Stop on first failed gate.
```

## PROMPT 09 - Hardening, pilot va handoff

```text
Activate project-shepherd, compliance-auditor, test-automation-engineer,
evidence-collector, technical-writer and reality-checker.

WORK:
1. Run lint, typecheck, unit, integration, contract, migration, security,
   accessibility, performance and backup/restore tests.
2. Run AI/RAG eval suite and prompt-injection cases.
3. Execute pilot parallel-run and reconcile every critical indicator.
4. Create admin guide, user guide, SOP, incident/rollback/runbook and training plan.
5. Produce release evidence index and GO/NO-GO decision.

Do not deploy or publish. Human release approval is mandatory.
```

## ANTIGRAVITY REVIEW D - Final release

```text
Use agency-compliance-auditor, agency-data-privacy-officer,
agency-evidence-collector and agency-reality-checker.
Independently verify all release gates, critical user flows and evidence locators.
Default to NEEDS WORK unless production readiness is demonstrated by actual test output,
screenshots, reconciliation, restore rehearsal and signed business acceptance.
Save docs/qa/release-readiness.md.
```

