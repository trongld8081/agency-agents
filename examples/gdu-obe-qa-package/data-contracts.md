# Data model, formulas and contracts

## 1. Core entities

| Domain | Entities |
|---|---|
| Organization | faculty, department, program, academic_term, cohort |
| Curriculum | curriculum_version, course, course_version, peo, plo, clo |
| Mapping | peo_plo_map, course_plo_map, clo_plo_map, assessment_clo_map |
| Assessment | assessment, assessment_version, item, item_option, blueprint |
| Results | student_pseudonym, enrollment, response, score, import_batch |
| Analytics | exam_analysis_run, item_metric, attainment_rule, attainment_run, attainment_result |
| Survey | survey_instrument, survey_version, survey_round, survey_response, survey_theme |
| QA | evidence_requirement, evidence_version, improvement_action, effectiveness_review |
| Governance | approval, audit_event, ai_run, prompt_version, export_request |

Tat ca entity authoritative co `id`, `version`, `status`, `created_at/by`, `updated_at/by`; published/approved record khong mutable.

## 2. Formula registry

Moi metric phai dang ky:

```json
{
  "metric_code": "ITEM_DIFFICULTY",
  "formula_version": "1.0.0",
  "definition": "number_correct / number_valid_responses",
  "valid_population_rule": "exclude_missing_and_voided",
  "minimum_n": 20,
  "rounding": 4,
  "owner": "GDU-QA",
  "status": "draft",
  "approved_by": null
}
```

`minimum_n` chi la placeholder; GDU va chuyen gia do luong phai phe duyet.

## 3. Statistical formulas

### Item difficulty

`p = correct_responses / valid_responses`.

### Upper-lower discrimination

`D = p_upper - p_lower`; ty le nhom tren/duoi la cau hinh, khong hard-code.

### Point-biserial

Tinh tu item score nhi phan va total score da loai item dang xet de tranh part-whole inflation.

### KR-20

Chi dung khi item dichotomous va cac dieu kien dien giai phu hop. Tra ve `not_applicable` neu khong dap ung schema.

### Cronbach alpha

Khong tu dong dien giai alpha cao la validity cao. Bao cao so item, sample size, missing policy va confidence/limitations.

## 4. Attainment contract

```json
{
  "rule_id": "uuid",
  "version": "1.0.0",
  "scope": {
    "program_version_id": "uuid",
    "term_id": "uuid",
    "course_version_id": "uuid"
  },
  "scale": {"minimum": 0, "maximum": 100},
  "student_clo_threshold": 50,
  "class_clo_target_rate": 70,
  "missing_policy": "exclude_with_reason",
  "components": [
    {
      "assessment_version_id": "uuid",
      "clo_id": "uuid",
      "weight": 0.4
    }
  ],
  "status": "draft",
  "approved_by": null
}
```

Thresholds tren chi la vi du, khong phai quy dinh GDU.

## 5. Agent output contract

```json
{
  "status": "draft|needs_review|approved|failed",
  "version": "1.0",
  "result": {},
  "sources_used": [
    {"source_id": "uuid", "locator": "page/section/record"}
  ],
  "assumptions": [],
  "missing_information": [],
  "confidence_score": 0,
  "risk_level": "low|medium|high",
  "needs_human_approval": true,
  "validation": {
    "passed": false,
    "checks": [],
    "errors": []
  }
}
```

Parse fail -> one schema-repair attempt -> fail closed. Khong trich plain text tu output loi de tiep tuc workflow.

## 6. Audit contract

```json
{
  "trace_id": "uuid",
  "event_id": "uuid",
  "event_type": "attainment.calculated.v1",
  "actor": {"type": "human|service|agent", "id": "pseudonymous-id"},
  "action": "calculate_attainment",
  "resource": {"type": "attainment_run", "id": "uuid"},
  "input_refs": ["import-batch:uuid", "rule:uuid@1.0.0"],
  "prompt_version": null,
  "model": null,
  "result": "success|rejected|failed",
  "occurred_at": "ISO-8601"
}
```

## 7. Reconciliation checks

- Import row equation: input = accepted + rejected + duplicate/ignored.
- Score equation: component totals agree with source within approved tolerance.
- Published map: no orphan, invalid version or broken weight.
- Attainment: numerator/denominator and exclusions exported with run.
- Survey: invitations = completed + partial + nonresponse + invalid where source supports it.
- Evidence: accepted claim must have at least one approved evidence locator.

