# Nam mo-dun cua GDU OBE & Quality Analytics Suite

## Nguyen tac pham vi

- `[DU KIEN]` Mot nen tang web noi bo, giao dien tieng Viet, responsive desktop/tablet.
- `[CAN XAC NHAN]` Nguon master data chinh thuc: SIS, LMS, Excel hay he thong khac.
- `[DE XUAT]` Pilot mot CTDT, mot hoc ky, toi da 30 hoc phan truoc khi mo rong.
- Khong de LLM quyet dinh diem, muc dat chuan dau ra, ket luan kiem dinh hoac phe duyet cai tien.

## 1. GDU OBE Designer

### Nguoi dung

- Chuyen vien dao tao/DBCL.
- Truong khoa, chu nhiem chuong trinh.
- Giang vien phu trach hoc phan.
- Lanh dao phe duyet.

### Chuc nang Must

1. Quan ly phien ban CTDT, PEO, PLO, CLO va hoc phan.
2. Mapping PLO-PEO, course-PLO, CLO-PLO va assessment-CLO.
3. Kiem tra dong tu Bloom, mot CLO co qua nhieu nang luc, trong so mapping va coverage gap.
4. Curriculum map I/R/M hoac thang GDU duoc phe duyet.
5. Workflow draft-review-approved-published-archived.
6. So sanh hai phien ban va xuat Excel/Word/PDF.
7. Audit nguoi sua, noi dung truoc/sau, thoi gian va ly do.

### Quy tac nghiep vu toi thieu

- PLO/CLO phai thuoc mot phien ban CTDT/hoc phan cu the.
- Du lieu da published khong duoc sua tai cho; phai tao version moi.
- Moi assessment phai map toi it nhat mot CLO neu duoc dung cho direct attainment.
- Tong trong so assessment cua mot hoc phan phai bang 100%, sai so cho phep cau hinh.
- Mapping do AI de xuat luon o trang thai `suggested`; con nguoi phai phe duyet.

### Acceptance criteria

- Khong ton tai orphan CLO/PLO trong phien ban published.
- Coverage report phat hien dung PLO chua duoc gioi thieu/cung co/lam chu.
- Version diff hien thi day du them, sua, xoa va thay doi mapping.
- User khong dung scope khoa/chuong trinh bi tu choi o API, khong chi an nut tren UI.

## 2. GDU Exam Analytics

### Chuc nang Must

1. Import danh sach lop, sinh vien da pseudonymize, bai danh gia, cau hoi va diem.
2. Validation schema, preview, error row, idempotency key va rollback batch.
3. Pho diem theo lop, giang vien, khoa, khoa hoc va hoc ky.
4. Item difficulty, discrimination, point-biserial, distractor analysis.
5. KR-20 cho item nhi phan; Cronbach alpha khi thang do/danh gia phu hop.
6. So sanh de/nhom/lop co canh bao sample size va missingness.
7. Bien ban review de va danh sach item can chinh sua.

### Canh bao hoc thuat bat buoc

- Do phan hoa cua item khong dong nghia voi do gia tri cua de.
- KR-20/Cronbach alpha do tinh nhat quan noi bo, khong chung minh de do dung CLO.
- Content validity can mapping de-CLO, blueprint, expert review va evidence rieng.
- Khong so sanh giao vien/lop neu chua kiem soat khac biet dau vao, co mau va dieu kien danh gia.

### Acceptance criteria

- Tong so ban ghi hop le + loi + trung bang tong so dong dau vao.
- Chay lai cung mot file/batch khong tao ban ghi trung.
- Cong thuc duoc test bang bo du lieu vang va doi chieu tinh tay/R/Python doc lap.
- Dashboard khong hien thi nhom duoi nguong an danh do GDU phe duyet.

## 3. GDU Outcomes Analytics

### Chuc nang Must

1. Cau hinh direct/indirect measures, trong so va threshold theo phien ban.
2. Tinh attainment cap student-CLO, class-CLO, course-CLO, cohort-PLO.
3. Drill-down tu PLO den course, CLO, assessment va evidence batch.
4. Phan tich gap theo khoa, cohort, hoc ky va nhom nguoi hoc duoc phep.
5. Chot ky tinh toan; recalculation tao run moi thay vi ghi de.
6. Improvement action lien ket voi chi so chua dat va lan do tiep theo.

### Quy tac tinh toan mac dinh de de xuat

- Raw evidence duoc chuan hoa ve thang 0-100 truoc khi tong hop.
- Student-CLO = tong diem cac assessment components map toi CLO theo trong so da phe duyet.
- Class-CLO rate = ty le sinh vien du nguong tren tap sinh vien hop le.
- PLO khong duoc tinh bang trung binh don gian neu course contribution weights khac nhau.
- Missing, exempt, absent va incomplete phai co chinh sach rieng; khong mac dinh bang 0.

### Acceptance criteria

- Moi con so co the truy vet den formula version va input batch.
- Recalculation khong thay doi run da khoa.
- Ket qua pilot trung voi file chuan da duyet trong sai so `<= 0.01` diem phan tram, tru khi GDU chon sai so khac.
- Export bao gom metadata, dinh nghia, thoi diem chay va han che dien giai.

## 4. GDU Survey QA

### Chuc nang Must

1. Registry doi tuong, dot khao sat, phieu hoi, version, owner va muc dich.
2. Import response tu he thong hien tai; khong thu thap PII khong can thiet.
3. Response rate, missingness, descriptive statistics va reliability phu hop.
4. Phan tich nhom/chu de y kien mo voi trich dan da an danh.
5. Canh bao mau nho, nonresponse bias va cau hoi dao chieu.
6. Tao insight draft; owner phe duyet truoc khi dua vao bao cao.
7. Lien ket insight-action-owner-deadline-evidence-effectiveness.

### Acceptance criteria

- Instrument version bat bien sau khi mo dot khao sat.
- AI theme khong co trich dan/response locator thi khong duoc accepted.
- Bao cao phan biet du lieu, suy luan va khuyen nghi.
- Khong drill-down den ca nhan neu vi pham nguong an danh.

## 5. GDU Evidence & Improvement

### Chuc nang Must

1. Danh muc tieu chuan/tieu chi, yeu cau minh chung va owner.
2. Kho metadata va lien ket toi file goc; checksum de phat hien thay doi.
3. Gap analysis: missing, expired, duplicate, wrong period, pending approval.
4. CAPA/improvement plan: root cause, action, owner, due date, KPI, evidence.
5. Workflow review-approve-close-reopen va effectiveness review.
6. Report pack theo CTDT, hoc ky, nam hoc va dot kiem dinh.

### Acceptance criteria

- Khong danh dau hoan thanh neu thieu evidence va approval bat buoc.
- File bi thay doi sau phe duyet tao canh bao checksum.
- Moi action qua han hien tren dashboard va audit log.
- Bao cao co evidence locator, khong sinh claim khong co nguon.

