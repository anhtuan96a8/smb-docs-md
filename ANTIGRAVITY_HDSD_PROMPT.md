# Prompt: Viết lại HDSD SmartBooks — Hướng người dùng cuối

## Bối cảnh

**SmartBooks** là phần mềm kế toán desktop (VB.NET, SQL Server) dành cho doanh nghiệp vừa và nhỏ. Tài liệu HDSD này phục vụ **kế toán viên và kế toán trưởng** — không phải lập trình viên hay quản trị hệ thống.

Tài liệu hiện tại được migrate từ GitBook sang Docsify tại:
```
E:\Github\smb-docs-md\smartbooks-windows-guideline\vietnamese\
```

---

## Mục tiêu viết lại

Viết lại từng trang `.md` theo hướng:
1. **Người đọc là kế toán** — hiểu nghiệp vụ kế toán, không cần biết kỹ thuật phần mềm
2. **Mỗi màn hình phải có bối cảnh nghiệp vụ** — phạm vi áp dụng, liên quan đến bước nào trong quy trình
3. **Giải thích trường dữ liệu theo ý nghĩa kế toán**, không chỉ mô tả UI
4. **Format đúng chuẩn Docsify** — nested bullets, heading phân cấp rõ ràng
5. **Hướng dẫn chi tiết**: bao gồm quy trình từng bước, các trường hợp đặc biệt, lưu ý khi thao tác

---

## Quy tắc FORMAT — Bắt buộc

### 1. Heading phân cấp

```markdown
# Tên trang (H1) — giữ nguyên, đã có sẵn

### Tên màn hình / Tên chức năng (H3)

Mô tả ngắn gọn mục đích nghiệp vụ.
```

**Không dùng H2 (`##`)** cho section nội dung — chỉ dùng H3 trở xuống.

### 2. Nested bullets — Phân biệt ý chính và ý con

**Đúng:**
```markdown
- **Thông tin chung (Header):**
  - Số tham chiếu: Mặc định `<NEW>` khi thêm mới; nhấn **F3** để tìm chứng từ cũ.
  - Ngày chứng từ / Tháng kế toán: Hệ thống tự hiển thị theo ngày hiện tại.
  - Loại tiền / Tỷ giá: Mặc định VND — tỷ giá 1.00; chọn ngoại tệ nếu giao dịch phát sinh bằng USD/EUR.

- **Lưới chi tiết:**
  - TK Nợ / TK Có: Nhập trực tiếp hoặc nhấn **F3** để tra cứu tài khoản.
  - Thành tiền: Số tiền phát sinh theo nguyên tệ.
```

**Sai (GitBook artifact — xóa hết `<!-- -->`):**
```markdown
- **Thông tin chung (Header):**

<!-- -->

- Số tham chiếu: ...

<!-- -->

- **Lưới chi tiết:**
```

**Quy tắc:**
- Ý chính (nhóm): `- **Tên nhóm:**`
- Ý con: `  - Tên trường: Mô tả` (2 dấu cách thụt vào)
- Ý cháu (nếu cần): `    - Chi tiết` (4 dấu cách)
- **Xóa toàn bộ** dòng `<!-- -->` trong file

### 3. Callout / Ghi chú

```markdown
> **Lưu ý:** Chứng từ phải ở trạng thái Hold trước khi Ghi sổ.

> **Ví dụ nghiệp vụ:** Khi phân bổ chi phí trả trước hàng tháng, dùng màn hình này để hạch toán Nợ 642 / Có 142.
```

### 4. Bước thực hiện tuần tự

Dùng danh sách **đánh số** khi có quy trình tuần tự:
```markdown
1. Nhấn **Thêm mới** để tạo chứng từ.
2. Chọn **Loại tiền** và nhập **Tỷ giá** nếu giao dịch ngoại tệ.
3. Nhập từng dòng định khoản: TK Nợ, TK Có, Số tiền.
4. Nhấn **Lưu** → chứng từ ở trạng thái Hold.
5. Vào **Ghi sổ nhiều chứng từ** để ghi sổ hàng loạt.
```

---

## Cấu trúc nội dung mỗi màn hình

Mỗi màn hình/chức năng viết theo template sau:

```markdown
### Tên màn hình

**Nghiệp vụ áp dụng:** [1–2 câu mô tả bối cảnh nghiệp vụ — phạm vi sử dụng và vị trí trong quy trình kế toán]

**Ví dụ nghiệp vụ:** [1 ví dụ cụ thể: hạch toán gì, tài khoản gì, số tiền minh họa — nếu có ảnh thì lấy dữ liệu từ ảnh]

![Ảnh màn hình](<đường dẫn ảnh>)

Để [tên hành động], người dùng thực hiện như sau:

1. [Bước 1 — hành động cụ thể trên giao diện]
2. [Bước 2 — ...]
3. [Bước 3 — ...]

- **Thông tin chung (Header):**
  - Trường 1: Giải thích ý nghĩa kế toán + lưu ý nếu có
  - Trường 2: Giải thích + các giá trị hợp lệ nếu cần

- **Lưới chi tiết:**
  - Cột 1: Ý nghĩa + cách nhập
  - Cột 2: ...

- **Các nút chức năng:**
  - Tên nút: Công dụng + điều kiện kích hoạt nếu có

- **Lưu ý khi thao tác:**
  - [Trường hợp đặc biệt 1: mô tả + cách xử lý]
  - [Trường hợp đặc biệt 2: ...]
  - [Sai lầm thường gặp + cách tránh]

> **Lưu ý:** Thông tin quan trọng về trạng thái chứng từ, ràng buộc nghiệp vụ, hoặc tác động đến module khác.
```

### Quy tắc về ảnh màn hình

Khi section có ảnh (`![...](...)`), **bắt buộc** lấy dữ liệu từ ảnh để viết ví dụ:
- Đọc số tài khoản, số tiền, ngày tháng, mã chứng từ xuất hiện trong ảnh
- Dùng chính xác những giá trị đó cho "Ví dụ nghiệp vụ" và mô tả trường
- Không dùng số minh họa tùy ý nếu ảnh đã cung cấp dữ liệu thực tế

---

## Quy tắc NỘI DUNG — Bắt buộc

### Được viết
- Tên màn hình theo giao diện phần mềm (VD: "Bút toán tổng hợp", "Phiếu thu")
- Tên tài khoản kế toán theo TT200/TT133 (VD: TK 111, TK 331)
- Nghiệp vụ kế toán thực tế (VD: "Hạch toán Nợ 642 / Có 142 khi phân bổ chi phí")
- Tên phím tắt và nút bấm trên giao diện (F3, Enter, nút Lưu...)
- Trạng thái chứng từ (Hold, Released, Cancelled)
- Quy trình từng bước theo đúng thứ tự thao tác trên phần mềm
- Các trường hợp đặc biệt: chứng từ đã Released không sửa được, kỳ đóng không nhập thêm...
- Mối liên hệ với màn hình/phân hệ khác: "Phiếu thu phát sinh tự động từ Hóa đơn AR"

### Không được viết
- Tên stored procedure: `usp_`, `sp_`
- Tên form code nội bộ: `GLEntry`, `ARInvoice`, `ICIssueS2`
- Tên file config: `AppConfig.xml`, `AppLan*.xml`
- Tên bảng SQL, tên cột database
- Chi tiết kỹ thuật về API, kết nối, cấu trúc dữ liệu
- **Thông tin bịa đặt hoặc không xác nhận được** — chỉ mô tả chức năng/trường dữ liệu quan sát được qua ảnh hoặc file gốc

### Tính chính xác — không thể thỏa hiệp

**Mọi nội dung phải đúng theo hai tiêu chuẩn:**

1. **Đúng logic kế toán**: Định khoản Nợ/Có phải hợp lệ theo TT200 hoặc TT133. Nếu không chắc nghiệp vụ cụ thể, mô tả theo nghiệp vụ phổ biến nhất và thêm lưu ý "tùy chính sách doanh nghiệp".

2. **Đúng luồng phần mềm**: Mô tả chỉ những bước/nút/trạng thái thực sự tồn tại trên giao diện — xác nhận qua ảnh màn hình hoặc nội dung file gốc. **Không bịa thêm chức năng, phím tắt, hay bước xử lý không quan sát được.**

> Nếu ảnh hoặc file gốc không cung cấp đủ thông tin cho một trường nào đó, viết mô tả chung chung thay vì đoán mò. VD: "Điền thông tin bổ sung nếu cần" thay vì bịa ra tên trường cụ thể.

---

## Hướng dẫn thêm nghiệp vụ kế toán

Mỗi chức năng cần có **1 đoạn nghiệp vụ** giải thích bối cảnh kế toán:

### Ví dụ: GL — Bút toán tổng hợp

**Hiện tại (thiếu nghiệp vụ):**
> Màn hình này dùng để hạch toán các nghiệp vụ kinh tế phát sinh.

**Nên viết thành:**
> **Nghiệp vụ áp dụng:** Hạch toán các nghiệp vụ phát sinh không thuộc phân hệ chuyên trách: bút toán điều chỉnh, phân bổ chi phí trả trước (142→642), trích trước chi phí (642→335), kết chuyển lãi/lỗ cuối kỳ (911→421).
>
> **Ví dụ nghiệp vụ:** *(Nếu ảnh màn hình có dữ liệu, dùng chính xác số liệu từ ảnh.)* Ví dụ minh họa: Cuối tháng phân bổ bảo hiểm trả trước — Nợ 642 / Có 142: 5.000.000đ.

### Ví dụ: CA — Phiếu chi

**Hiện tại:**
> Màn hình nhập phiếu chi tiền mặt.

**Nên viết thành:**
> **Nghiệp vụ áp dụng:** Ghi nhận các khoản chi tiền mặt từ quỹ: chi lương, chi mua vật tư, chi tạm ứng, hoàn ứng. Hệ thống tự hạch toán Có TK 111 và Nợ tài khoản chi phí/tài sản tương ứng.
>
> **Lưu ý khi thao tác:**
> - Phiếu đã ở trạng thái Released không thể sửa — phải hủy và lập phiếu mới.
> - Kỳ kế toán đã đóng: hệ thống không cho phép ghi sổ — cần mở lại kỳ trước khi xử lý.

---

## Danh sách file cần viết lại (ưu tiên)

### GL — Kế toán tổng hợp
- `phan-he-ke-toan-tong-hop/phan-muc-cai-dat-set-up.md`
- `phan-he-ke-toan-tong-hop/phan-muc-nhap-lieu-input.md` ← ưu tiên cao (nhiều màn hình)
- `phan-he-ke-toan-tong-hop/phan-muc-xu-ly-du-lieu-proccess.md`
- `phan-he-ke-toan-tong-hop/chi-tiet-hach-toan-inquiry.md`
- `phan-he-ke-toan-tong-hop/phan-muc-bao-cao-reports.md`

### AP — Kế toán phải trả
- `phan-he-ke-toan-phai-tra/phan-muc-nhap-lieu.md` ← ưu tiên cao
- `phan-he-ke-toan-phai-tra/phan-muc-xu-ly.md`

### AR — Kế toán phải thu
- `phan-he-ke-toan-phai-thu/phan-muc-nhap-lieu.md` ← ưu tiên cao

### CA — Tiền mặt
- `phan-he-tien-mat/phan-muc-nhap-lieu.md`
- `phan-he-tien-mat/4.3-xu-ly-chung-tu.md`

*(Các phân hệ còn lại: FA, IN, EI làm sau)*

---

## Quy trình làm từng file

1. **Đọc file hiện tại** — xác định các màn hình, trường dữ liệu, và nút chức năng có sẵn
2. **Xem ảnh màn hình** (nếu có) — ghi nhận dữ liệu thực tế: số tài khoản, số tiền, mã chứng từ, trạng thái hiển thị
3. **Xóa toàn bộ `<!-- -->`** artifacts
4. **Fix nested bullets** — thêm 2 dấu cách thụt lề cho ý con
5. **Thêm "Nghiệp vụ áp dụng"** ở đầu mỗi màn hình — phạm vi và vị trí trong quy trình
6. **Thêm "Ví dụ nghiệp vụ"** — dùng dữ liệu từ ảnh nếu có, không tự bịa số liệu
7. **Viết quy trình từng bước** (danh sách đánh số) cho luồng thao tác chính
8. **Thêm mục "Lưu ý khi thao tác"** — trường hợp đặc biệt, ràng buộc, sai lầm thường gặp
9. **Thêm Ghi chú / Lưu ý** với `>` blockquote cho thông tin về trạng thái, kỳ kế toán, tác động module khác
10. **Kiểm tra tính chính xác**: định khoản đúng TT200/TT133, luồng đúng với phần mềm, không có SP name, không có form code nội bộ

---

## Checklist hoàn thành mỗi file (VN)

- [ ] Không còn `<!-- -->` trong file
- [ ] Nested bullets thụt lề đúng (2 spaces cho ý con)
- [ ] Mỗi màn hình có "Nghiệp vụ áp dụng" (1–2 câu, đúng bối cảnh kế toán)
- [ ] Ít nhất 1 ví dụ nghiệp vụ kế toán có tài khoản cụ thể — dùng dữ liệu từ ảnh nếu có
- [ ] Quy trình thao tác chính dùng danh sách đánh số
- [ ] Có mục "Lưu ý khi thao tác" với ít nhất 1 trường hợp đặc biệt hoặc ràng buộc
- [ ] Lưu ý quan trọng về trạng thái/kỳ/module khác dùng `>` blockquote
- [ ] Không có tên SP/stored proc (`usp_`, `sp_`)
- [ ] Không có tên form code nội bộ
- [ ] Định khoản Nợ/Có hợp lệ theo TT200/TT133
- [ ] Không mô tả chức năng/trường/bước không quan sát được qua ảnh hoặc file gốc

---

## Hướng dẫn làm phiên bản đa ngôn ngữ (EN/KR/JP/KH/CN)

Site `local.docs.ssaudit.com` dùng **Vietnamese** làm nguồn chuẩn và các bản sub tương ứng: **English (EN)**, **Korean (KR)**, **Japanese (JP)**, **Khmer (KH)**, **Chinese (CN)**.  
Sau khi hoàn thành VN, cần cập nhật EN/KR/JP/KH/CN theo cùng chuẩn chất lượng, cùng cấu trúc heading, bullet, ảnh và ví dụ nghiệp vụ.

### Vị trí thư mục

```
smartbooks-windows-guideline/
├── vietnamese/          ← nguồn chuẩn
├── english/             ← EN
├── korean/              ← KR
├── japanese/            ← JP (tạo nếu chưa có)
├── khmer/               ← KH (tạo nếu chưa có)
└── chinese/             ← CN (tạo nếu chưa có)
```

### Mapping tên file VN → EN/KR/JP/KH/CN

| Module | File VN | File EN/KR/JP/KH/CN |
|--------|---------|------------|
| GL Setup | `phan-he-ke-toan-tong-hop/phan-muc-cai-dat-set-up.md` | `general-ledger-module/setup-section.md` |
| GL Input | `phan-he-ke-toan-tong-hop/phan-muc-nhap-lieu-input.md` | `general-ledger-module/input-section.md` |
| GL Process | `phan-he-ke-toan-tong-hop/phan-muc-xu-ly-du-lieu-proccess.md` | `general-ledger-module/process-section.md` |
| GL Inquiry | `phan-he-ke-toan-tong-hop/chi-tiet-hach-toan-inquiry.md` | `general-ledger-module/all-journal-entries-detail-inquiry.md` |
| GL Reports | `phan-he-ke-toan-tong-hop/phan-muc-bao-cao-reports.md` | `general-ledger-module/reports-section.md` |
| AP Input | `phan-he-ke-toan-phai-tra/phan-muc-nhap-lieu.md` | `account-payable-module/input-section.md` |
| AR Input | `phan-he-ke-toan-phai-thu/phan-muc-nhap-lieu.md` | `account-receivable-module/input-section.md` |
| CA Input | `phan-he-tien-mat/phan-muc-nhap-lieu.md` | `cash-management-module/input-section.md` |

*(Các module còn lại: FA, IN, EI, Budget mapping tương tự — folder name theo tiếng Anh)*

---

### Nguyên tắc dịch EN

**VN là nguồn chuẩn** — EN phải có cùng cấu trúc và độ sâu nội dung với bản VN đã cập nhật. Với JP/KH/CN, dùng cùng nguyên tắc: dịch từ VN, chỉ dùng EN/KR làm nguồn tham khảo phụ khi câu VN khó hiểu.

**Thuật ngữ kế toán tiếng Anh chuẩn:**

| Tiếng Việt | Tiếng Anh |
|------------|-----------|
| Ghi sổ | Post / Post voucher |
| Chứng từ | Voucher / Transaction |
| Hạch toán | Record / Book |
| Nợ / Có | Debit / Credit |
| Tài khoản | Account |
| Phải thu | Account Receivable (AR) |
| Phải trả | Account Payable (AP) |
| Tiền mặt | Cash |
| Kỳ kế toán | Accounting period / Accounting month |
| Bút toán kết chuyển | Closing entry / Transfer entry |
| Phân bổ | Allocation / Amortization |
| Trích trước | Accrual |
| Tạm ứng | Advance payment |
| Hoàn ứng | Advance settlement |
| Bù trừ công nợ | Netting / Offset payables and receivables |
| Chênh lệch tỷ giá | Foreign exchange difference |
| Giá vốn hàng bán | Cost of goods sold (COGS) |
| Tài sản cố định | Fixed asset |
| Khấu hao | Depreciation |
| Chi phí trả trước | Prepaid expenses |
| Hold (trạng thái) | Hold / Draft |
| Released (trạng thái) | Posted / Released |

**Cấu trúc section EN (dùng tiếng Anh tương đương):**

```markdown
### General journal entry

**When to use:** Record transactions not covered by dedicated sub-modules: adjusting entries, prepaid expense allocation (142→642), accruals (642→335), closing entries (911→421).

> **Example:** End-of-month prepaid insurance allocation — Dr 642 / Cr 142: 5,000,000 VND.

To create a general journal entry:

- **Header information:**
  - Reference no.: Defaults to `<NEW>` for new entries; press **F3** to retrieve existing vouchers.
  - Voucher date / Accounting month / Voucher no.: Auto-populated based on system date and configuration.
  - Status / Currency / Exchange rate: Select voucher status and currency (default VND, rate 1.00).
  - Description (VN/EN/KR): Enter a brief description of the transaction.

- **Journal entry grid:**
  - Debit account / Credit account: Type directly or press **F3** to look up.
  - Amount / Converted amount: Transaction amount in original currency and VND equivalent.
  - Customer / Supplier code, Invoice no., Serial no., Invoice date: Required for AR/AP tracking and VAT reporting.
  - Cost centre / Project / Profit centre: Select allocation dimension as needed.

- **Action buttons:**
  - Prev / Next: Navigate between vouchers.
  - Export grid: Export journal lines to Excel.
  - Print voucher: Print or export PDF.
  - Save / Copy / New / Delete / Close: Standard operations.

> **Note:** After saving, the voucher status is Hold. Go to **Process → Post multiple vouchers** to post in bulk.
```

---

### Nguyên tắc dịch KR (Tiếng Hàn)

**VN là nguồn chuẩn** — KR phải có cùng cấu trúc với bản VN đã cập nhật. JP/KH/CN cũng phải giữ cùng cấu trúc, số heading, bullet nesting, blockquote và ảnh như bản VN.

**Thuật ngữ kế toán tiếng Hàn chuẩn:**

| Tiếng Việt | 한국어 |
|------------|--------|
| Ghi sổ | 전기 (轉記) |
| Chứng từ | 전표 |
| Hạch toán | 회계처리 |
| Nợ / Có | 차변 / 대변 |
| Tài khoản | 계정과목 |
| Phải thu | 매출채권 (AR) |
| Phải trả | 매입채무 (AP) |
| Tiền mặt | 현금 |
| Kỳ kế toán | 회계기간 / 회계월 |
| Bút toán kết chuyển | 결산분개 |
| Phân bổ | 배부 / 상각 |
| Trích trước | 발생주의 계상 |
| Tạm ứng | 가지급금 |
| Hoàn ứng | 가지급금 정산 |
| Bù trừ công nợ | 채권채무 상계 |
| Chênh lệch tỷ giá | 외화환산차손익 |
| Giá vốn hàng bán | 매출원가 |
| Tài sản cố định | 유형자산 |
| Khấu hao | 감가상각 |
| Chi phí trả trước | 선급비용 |
| Hold (trạng thái) | 대기 (Hold) |
| Released (trạng thái) | 전기완료 |

**Cấu trúc section KR (dùng tiếng Hàn tương đương với VN):**

```markdown
### 전표 입력

**사용 시기:** 전담 서브모듈이 없는 거래를 기록할 때 사용합니다: 수정분개, 선급비용 배부 (142→642), 발생주의 계상 (642→335), 결산분개 (911→421).

> **업무 예시:** 월말 선급보험료 배부 — 차변 642 / 대변 142: 5,000,000 VND.

전표를 입력하려면 다음과 같이 합니다:

- **기본 정보 (Header):**
  - 전표번호: 신규 입력 시 기본값 `<NEW>`; **F3** 키를 눌러 기존 전표 조회 가능.
  - 전표일자 / 회계월 / 전표번호: 시스템 날짜 및 설정에 따라 자동 입력.
  - 처리방식 / 통화 / 환율: 전표 상태 및 통화 선택 (기본값 VND, 환율 1.00).
  - 적요 (VN/EN/KR): 거래 내용 요약 입력.

- **분개 상세 입력:**
  - 차변계정 / 대변계정: 직접 입력하거나 **F3** 키로 계정과목 조회.
  - 금액 / 환산금액: 원통화 금액 및 VND 환산금액.
  - 거래처코드, 세금계산서번호, 일련번호, 발행일: AR/AP 관리 및 부가세 신고를 위해 입력.
  - 원가중심 / 프로젝트 / 이익중심: 필요시 배부 기준 선택.

- **기능 버튼:**
  - 이전 / 다음: 인접 전표 이동.
  - 그리드 내보내기: 분개 데이터를 Excel로 출력.
  - 전표 인쇄: 양식에 따라 인쇄 또는 PDF 출력.
  - 저장 / 복사 / 신규 / 삭제 / 닫기: 기본 작업 버튼.

> **주의:** 저장 후 전표 상태는 대기(Hold)입니다. **처리 → 일괄 전기** 메뉴에서 일괄 전기하세요.
```

---

### Quy trình làm EN/KR/JP/KH/CN

1. **Đọc file VN đã cập nhật** — lấy làm nguồn chuẩn cấu trúc + nội dung
2. **Đọc file EN/KR/JP/KH/CN hiện tại** — nếu file đã có, xác định những gì cần giữ lại và phần nào cần dịch tiếp
3. **Dịch theo cấu trúc VN** — giữ nguyên heading, bullet nesting, blockquote, ảnh và thứ tự section
4. **Dùng thuật ngữ bảng mapping** ở trên và phụ lục JP/KH/CN bên dưới — không dịch tùy tiện
5. **Giữ nguyên tên nút bấm** theo giao diện thực tế. Nếu chưa có UI JP/KH/CN, giữ tên nút theo EN hoặc theo chữ thấy trên ảnh, không tự bịa nhãn mới.
6. **Xóa `<!-- -->` artifacts** — cùng vấn đề với VN
7. **Kiểm tra**: không có SP names, không có form code nội bộ

### Checklist bổ sung cho EN/KR/JP/KH/CN

- [ ] Cấu trúc heading và bullet khớp với bản VN
- [ ] Thuật ngữ kế toán đúng theo bảng mapping
- [ ] Tên nút bấm khớp với giao diện thực tế của phần mềm; nếu chưa có UI JP/KH/CN, giữ nhãn theo ảnh hoặc theo bản EN hiện có
- [ ] Nhãn mở đầu theo đúng ngôn ngữ có ở đầu mỗi màn hình: "When to use" / "사용 시기" / "適用業務" / "ការប្រើប្រាស់" / "适用业务"
- [ ] Ví dụ nghiệp vụ được dịch và giữ số tài khoản (TK 111, TK 642...) — dữ liệu từ ảnh nếu có
- [ ] Quy trình từng bước và lưu ý đặc biệt đã được dịch đầy đủ, không bỏ sót
- [ ] Không tự thêm chức năng hoặc trường không có trong bản VN gốc
---

## Phụ lục dịch JP/KH/CN

### Quy ước mã ngôn ngữ và thư mục

| Mã | Thư mục đề xuất | Ngôn ngữ |
|----|-----------------|----------|
| `en` | `english/` | English |
| `kr` | `korean/` | Korean |
| `jp` | `japanese/` | Japanese |
| `kh` | `khmer/` | Khmer |
| `cn` | `chinese/` | Chinese (Simplified) |

**Quy tắc tạo file mới:** Nếu thư mục JP/KH/CN chưa tồn tại, tạo cùng cấu trúc thư mục và tên file như EN/KR. Ví dụ `english/general-ledger-module/input-section.md` tương ứng với `japanese/general-ledger-module/input-section.md`, `khmer/general-ledger-module/input-section.md`, `chinese/general-ledger-module/input-section.md`.

### Nhãn section chuẩn theo ngôn ngữ

| VN | EN | KR | JP | KH | CN |
|----|----|----|----|----|----|
| Nghiệp vụ áp dụng | When to use / Applicable operation | 사용 시기 / 적용 업무 | 適用業務 | ការប្រើប្រាស់ | 适用业务 |
| Ví dụ nghiệp vụ | Business example / Example | 업무 예시 / 예시 | 業務例 | ឧទាហរណ៍អាជីវកម្ម | 业务示例 |
| Thông tin chung | Header information | 기본 정보 / 헤더 정보 | 基本情報 (Header) | ព័ត៌មានទូទៅ (Header) | 基本信息 (Header) |
| Lưới chi tiết | Detail grid | 상세 그리드 | 明細グリッド | តារាងលម្អិត | 明细表格 |
| Các nút chức năng | Function buttons | 기능 버튼 | 機能ボタン | ប៊ូតុងមុខងារ | 功能按钮 |
| Lưu ý khi thao tác | Operational notes | 운영 시 주의사항 | 操作時の注意 | ចំណាំពេលប្រើប្រាស់ | 操作注意事项 |
| Hệ thống tự kiểm tra khi Lưu | System validations on Save | 저장 시 시스템 검증 | 保存時のシステム検証 | ការត្រួតពិនិត្យរបស់ប្រព័ន្ធពេលរក្សាទុក | 保存时系统校验 |
| Lưu ý | Note | 주의 | 注意 | ចំណាំ | 注意 |

### Thuật ngữ kế toán JP

| Tiếng Việt | 日本語 |
|------------|--------|
| Ghi sổ | 転記 / 記帳 |
| Chứng từ | 伝票 |
| Hạch toán | 会計処理 |
| Nợ / Có | 借方 / 貸方 |
| Tài khoản | 勘定科目 |
| Phải thu | 売掛金 (AR) |
| Phải trả | 買掛金 (AP) |
| Tiền mặt | 現金 |
| Kỳ kế toán | 会計期間 / 会計月 |
| Bút toán kết chuyển | 決算仕訳 / 振替仕訳 |
| Phân bổ | 配賦 / 償却 |
| Trích trước | 未払計上 / 発生主義計上 |
| Tạm ứng | 仮払金 |
| Hoàn ứng | 仮払金精算 |
| Bù trừ công nợ | 債権債務相殺 |
| Chênh lệch tỷ giá | 為替差損益 |
| Giá vốn hàng bán | 売上原価 |
| Tài sản cố định | 固定資産 |
| Khấu hao | 減価償却 |
| Chi phí trả trước | 前払費用 |
| Hold (trạng thái) | 保留 (Hold) / 下書き |
| Released (trạng thái) | 転記済み (Released) |

### Thuật ngữ kế toán KH

| Tiếng Việt | ភាសាខ្មែរ |
|------------|------------|
| Ghi sổ | កត់ត្រាចូលសៀវភៅគណនេយ្យ / Post |
| Chứng từ | ប័ណ្ណប្រតិបត្តិការ / ឯកសារយោង |
| Hạch toán | កត់ត្រាគណនេយ្យ |
| Nợ / Có | ឥណពន្ធ / ឥណទាន |
| Tài khoản | គណនី |
| Phải thu | គណនីត្រូវទទួល (AR) |
| Phải trả | គណនីត្រូវបង់ (AP) |
| Tiền mặt | សាច់ប្រាក់ |
| Kỳ kế toán | រយៈពេលគណនេយ្យ / ខែគណនេយ្យ |
| Bút toán kết chuyển | ការកត់ត្រាបិទគណនី |
| Phân bổ | ការបែងចែក / រំលស់ |
| Trích trước | ការកត់ត្រាចំណាយបង្គរ |
| Tạm ứng | ប្រាក់បុរេប្រទាន |
| Hoàn ứng | ការទូទាត់បុរេប្រទាន |
| Bù trừ công nợ | ការកាត់កងបំណុលនិងឥណទាន |
| Chênh lệch tỷ giá | ភាពខុសគ្នាអត្រាប្តូរប្រាក់ |
| Giá vốn hàng bán | ថ្លៃដើមទំនិញបានលក់ |
| Tài sản cố định | ទ្រព្យសកម្មថេរ |
| Khấu hao | រំលស់ |
| Chi phí trả trước | ចំណាយបង់មុន |
| Hold (trạng thái) | រង់ចាំ (Hold) |
| Released (trạng thái) | បានកត់ត្រា (Released) |

### Thuật ngữ kế toán CN

| Tiếng Việt | 中文（简体） |
|------------|--------------|
| Ghi sổ | 过账 |
| Chứng từ | 凭证 |
| Hạch toán | 会计处理 / 入账 |
| Nợ / Có | 借方 / 贷方 |
| Tài khoản | 会计科目 |
| Phải thu | 应收账款 (AR) |
| Phải trả | 应付账款 (AP) |
| Tiền mặt | 现金 |
| Kỳ kế toán | 会计期间 / 会计月份 |
| Bút toán kết chuyển | 结转分录 |
| Phân bổ | 分摊 / 摊销 |
| Trích trước | 预提 / 权责发生制计提 |
| Tạm ứng | 备用金 / 预付款 |
| Hoàn ứng | 备用金核销 / 预付款结算 |
| Bù trừ công nợ | 往来抵销 / 债权债务抵销 |
| Chênh lệch tỷ giá | 汇兑损益 |
| Giá vốn hàng bán | 销售成本 |
| Tài sản cố định | 固定资产 |
| Khấu hao | 折旧 |
| Chi phí trả trước | 待摊费用 / 预付费用 |
| Hold (trạng thái) | 暂存 (Hold) |
| Released (trạng thái) | 已过账 (Released) |

### Mẫu section JP

```markdown
### 総勘定元帳仕訳

**適用業務:** 専門モジュールに属さない取引を記録します: 修正仕訳、前払費用の配賦 (142→642)、未払費用の計上 (642→335)、期末損益振替 (911→421)。

> **業務例:** 月末に前払保険料を配賦 — 借方 642 / 貸方 142: 5,000,000 VND。
```

### Mẫu section KH

```markdown
### បញ្ចូលប័ណ្ណប្រតិបត្តិការទូទៅ

**ការប្រើប្រាស់:** ប្រើសម្រាប់កត់ត្រាប្រតិបត្តិការដែលមិនស្ថិតនៅក្នុងម៉ូឌុលជាក់លាក់: ការកែតម្រូវ, ការបែងចែកចំណាយបង់មុន (142→642), ការកត់ត្រាចំណាយបង្គរ (642→335), ការកត់ត្រាបិទគណនី (911→421)។

> **ឧទាហរណ៍អាជីវកម្ម:** ចុងខែ បែងចែកថ្លៃធានារ៉ាប់រងបង់មុន — ឥណពន្ធ 642 / ឥណទាន 142: 5,000,000 VND។
```

### Mẫu section CN

```markdown
### 总账凭证录入

**适用业务:** 用于记录不属于专门子模块的业务: 调整分录、预付费用分摊 (142→642)、费用预提 (642→335)、期末损益结转 (911→421)。

> **业务示例:** 月末分摊预付保险费 — 借方 642 / 贷方 142: 5,000,000 VND。
```

### Checklist riêng cho JP/KH/CN

- [ ] File nằm đúng thư mục `japanese/`, `khmer/`, `chinese/` và giữ cùng tên file như EN/KR.
- [ ] Giữ nguyên đường dẫn ảnh, số tài khoản, số chứng từ, ngày, số tiền, trạng thái Hold/Released/Cancelled.
- [ ] Dịch đầy đủ tất cả heading, bullet, blockquote, bảng và checklist từ bản VN nguồn.
- [ ] Không dịch tên file, đường dẫn, mã chứng từ, mã tài khoản, mã khách hàng/nhà cung cấp.
- [ ] Nếu chưa xác nhận nhãn UI JP/KH/CN, giữ nhãn nút theo EN hoặc đúng chữ trong ảnh; không tự tạo nhãn UI mới.
- [ ] Dùng EN/KR hiện có để đối chiếu phong cách, nhưng không bỏ sót hoặc rút gọn nội dung so với VN.
- [ ] Không để sót tiếng Việt trong bản JP/KH/CN, trừ tên riêng, ví dụ nghiệp vụ, hoặc nhãn UI thật sự hiển thị bằng tiếng Việt trên ảnh.
