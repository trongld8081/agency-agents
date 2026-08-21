# Plan-First Gate

## Current score

| Dimension | Score | Rationale |
|---|---:|---|
| Problem and users | 18/20 | Domains and primary users are known; final owner matrix missing |
| Input/data completeness | 11/20 | No actual GDU schemas, samples, mapping sheets or authoritative system contracts supplied in this request |
| Business-rule clarity | 12/20 | General formulas known; GDU thresholds, exclusions, versioning and approval rules unresolved |
| Acceptance criteria | 17/20 | Package defines measurable gates; business tolerances require approval |
| Testability/risk control | 18/20 | Golden tests, audit, privacy and reconciliation defined |
| **Total** | **76/100** | Below production threshold |

**Decision: NO-GO for production coding. GO for discovery, data profiling and scaffold preparation.**

KHONG chuyen sang thuc thi production - can xu ly cau hoi mo va chay lai Plan-First Gate.

## Blocking questions

1. He thong nao la source of truth cho CTDT, danh sach SV, dang ky hoc, diem, LMS va khao sat?
2. Co API/database access hay chi Excel/CSV? Ai la data owner phe duyet truy cap?
3. Mau Excel hien tai, ma khoa/CTDT/hoc phan/lop/SV va quy tac unique key la gi?
4. GDU dang dung dinh nghia va cong thuc CLO/PLO attainment nao? Threshold theo quy dinh nao?
5. Cach xu ly vang thi, mien thi, hoc lai, cai thien, chuyen diem, I/incomplete va diem dieu chinh?
6. Direct/indirect measures va trong so theo cap course/program la gi?
7. Blueprint de thi va mapping question-CLO hien co o dau? Co item-level responses khong?
8. Nguong sample size, an danh va quy tac khong hien thi nhom nho la bao nhieu?
9. Phieu khao sat nao trong pilot; scale, reverse-coded items va owner la ai?
10. Quy trinh phe duyet CTDT, de thi, diem, bao cao va improvement action gom nhung vai tro nao?
11. GDU dung Google Workspace, Microsoft Entra ID, LDAP hay danh tinh khac?
12. Chinh sach luu tru, xoa, export va backup du lieu diem/khao sat/minh chung?
13. Ha tang deployment: on-premise, cloud, VM, domain, TLS, VPN va email/SMS/Zalo?
14. Bao cao Word/Excel/PDF mau nao la bat buoc va ai ky duyet?
15. CTDT, hoc ky, khoa va so lop nao duoc chon cho pilot?

## Required discovery evidence

- Data dictionary va 3-5 file mau da an danh moi loai.
- Current-state workflow va approval matrix.
- Approved formulas/thresholds with document locator.
- Report templates and expected reconciliation output.
- Identity/infrastructure decision.
- Data protection and retention decision.

