# GDU OBE & Quality Analytics Suite - Implementation Package

Bo khoi dong trien khai Goi 1: OBE, khao thi va dam bao chat luong cho Truong Dai hoc Gia Dinh (GDU), dung `agency-agents` voi Claude Code va Google Antigravity.

## Ket luan kien truc

Khong xay nam ung dung tach roi. Xay mot nen tang mo-dun dung chung du lieu, danh tinh, phan quyen, audit va evidence:

1. **GDU OBE Designer** - quan ly PEO, PLO, CLO, ma tran va curriculum map.
2. **GDU Exam Analytics** - nhap diem/cau hoi, phan tich item, pho diem va chat luong de.
3. **GDU Outcomes Analytics** - tinh muc dat CLO/PLO, drill-down va improvement loop.
4. **GDU Survey QA** - quan ly khao sat, do tin cay, chu de y kien va action plan.
5. **GDU Evidence & Improvement** - kho minh chung, phat hien thieu, CAPA va bao cao.

## Trang thai Plan-First

- Package design: **GO**.
- Production coding: **NO-GO cho den khi cac cau hoi chan trong `plan-first-gate.md` duoc GDU xac nhan**.
- Nguyen tac: LLM chi de de xuat, tom tat va soan thao. Moi phep tinh diem, psychometrics va muc dat chuan dau ra phai do code xac dinh, co test va truy vet duoc.

## Cai bo agent duoc chon

Tu root cua repository:

```bash
PROJECT="/c/GDU/GDU-OBE-QA"
AGENTS_FILE="examples/gdu-obe-qa-package/agents.txt"

./scripts/install.sh \
  --tool claude-code \
  --path "$PROJECT/.claude/agents" \
  --agents-file "$AGENTS_FILE" \
  --dry-run

./scripts/install.sh \
  --tool claude-code \
  --path "$PROJECT/.claude/agents" \
  --agents-file "$AGENTS_FILE"

./scripts/convert.sh --tool antigravity

./scripts/install.sh \
  --tool antigravity \
  --path "$PROJECT/.agents/skills" \
  --agents-file "$AGENTS_FILE"
```

## Thu tu su dung

1. Doc `plan-first-gate.md`, tra loi cac cau hoi chan.
2. Chay `prompts/00-master-context.md` trong Claude Code.
3. Chay tung prompt trong `prompts/01-build-playbook.md`; khong gop thanh mot prompt dai.
4. Sau moi vertical slice, dung Antigravity de review doc lap va thu thap bang chung.
5. Chi pilot voi mot chuong trinh dao tao, mot hoc ky va du lieu da an danh.

## Thu tu build

| Phase | Vertical slice | Gate |
|---|---|---|
| 0 | Identity, RBAC, audit, master data | Security PASS |
| 1 | OBE Designer | Curriculum owner approves |
| 2 | Grade/item import and Exam Analytics | Reconciliation = 100% |
| 3 | CLO/PLO attainment | Parallel-run match |
| 4 | Survey QA | Instrument owner approves |
| 5 | Evidence & Improvement | QA office accepts evidence chain |
| 6 | Cross-module dashboard/export | Release readiness PASS |

## Definition of Done cap nen tang

- Business rules versioned and approved.
- Import idempotent; duplicate upload cannot duplicate records.
- Every computed indicator stores formula version, input batch and timestamp.
- Role and program scope enforced server-side.
- PII masked in logs and AI prompts.
- Unit, integration, contract, permission and reconciliation tests pass.
- Critical flows have screenshot/log evidence.
- Rollback and restore rehearsal completed.
- Human owner signs release decision.

## Noi dung package

- `applications.md`: pham vi va acceptance criteria cua nam mo-dun.
- `architecture.md`: kien truc, event flows, bao mat va deployment.
- `data-contracts.md`: mo hinh du lieu, cong thuc va JSON contracts.
- `governance-and-evals.md`: phan quyen, audit, eval va quality gates.
- `implementation-roadmap.md`: ke hoach trien khai 24 tuan.
- `plan-first-gate.md`: danh gia do tin cay va cau hoi chan.
- `prompts/`: bo prompt theo giai doan cho Claude Code va Antigravity.

