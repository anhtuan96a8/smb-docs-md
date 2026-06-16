# HDSD Change Tracker — SmartBooks

Mỗi khi logic / luồng thay đổi ảnh hưởng đến thao tác người dùng, thêm 1 entry vào file này.

**Cách dùng với Antigravity:**
> "Đọc file HDSD_CHANGE_TRACKER.md, tìm các entry có `Status: pending`, đọc AI_Docs link và HDSD link tương ứng, cập nhật HDSD theo mô tả. Sau khi xong đổi Status thành `done`."

Không cần đọc lại toàn bộ AI_Docs hay toàn bộ HDSD — chỉ đọc đúng file được link.

---

## Mapping: Module → HDSD Pages

> Tra bảng này khi thêm entry mới để biết link đúng.

| Module / Chức năng | AI_Docs (kỹ thuật) | HDSD Vietnamese | HDSD English | HDSD Korean |
|---|---|---|---|---|
| GL — Nhập liệu | `AI_Docs/GL/Forms/JournalTransNew.md` | `vietnamese/phan-he-ke-toan-tong-hop/phan-muc-nhap-lieu-input.md` | `english/general-ledger-module/input-section.md` | `korean/.../input-section.md` |
| GL — Xử lý (Ghi sổ) | `AI_Docs/GL/Forms/PostTransaction.md` | `vietnamese/phan-he-ke-toan-tong-hop/phan-muc-xu-ly-du-lieu-proccess.md` | `english/general-ledger-module/process-section.md` | — |
| GL — Bỏ ghi sổ | `AI_Docs/GL/Forms/UnReleaseForm.md` | `vietnamese/phan-he-ke-toan-tong-hop/phan-muc-xu-ly-du-lieu-proccess.md` | — | — |
| GL — Bù trừ công nợ (OF) | `AI_Docs/GL/Forms/JournalTrans.md` | `vietnamese/phan-he-ke-toan-tong-hop/phan-muc-nhap-lieu-input.md` | — | — |
| GL — Truy vấn | `AI_Docs/GL/Forms/GLInquiry.md` | `vietnamese/phan-he-ke-toan-tong-hop/chi-tiet-hach-toan-inquiry.md` | `english/general-ledger-module/all-journal-entries-detail-inquiry.md` | — |
| AP — Nhập liệu | `AI_Docs/AP/Forms/APVoucher.md` | `vietnamese/phan-he-ke-toan-phai-tra/phan-muc-nhap-lieu.md` | `english/account-payable-module/input-section.md` | — |
| AP — Xử lý | `AI_Docs/AP/Forms/` | `vietnamese/phan-he-ke-toan-phai-tra/phan-muc-xu-ly.md` | — | — |
| AP — Import Excel | `AI_Docs/AP/Forms/frmImportPreview.md` | `vietnamese/phan-he-ke-toan-phai-tra/phan-muc-nhap-lieu.md` | — | — |
| AR — Nhập liệu | `AI_Docs/AR/Forms/ARInvoice.md` | `vietnamese/phan-he-ke-toan-phai-thu/phan-muc-nhap-lieu.md` | `english/account-receivable-module/input-section.md` | — |
| AR — Import Excel | `AI_Docs/AR/Forms/frmImportPreview.md` | `vietnamese/phan-he-ke-toan-phai-thu/phan-muc-nhap-lieu.md` | — | — |
| CA — Nhập liệu | `AI_Docs/CA/Forms/` | `vietnamese/phan-he-tien-mat/phan-muc-nhap-lieu.md` | `english/cash-management-module/input-section.md` | — |
| CA — Xử lý | `AI_Docs/CA/Forms/` | `vietnamese/phan-he-tien-mat/4.3-xu-ly-chung-tu.md` | — | — |
| FA — Nhập liệu | `AI_Docs/FA/Forms/` | `vietnamese/phan-he-tai-san-co-dinh/` | — | — |
| Kho (IN) — Nhập/Xuất | `AI_Docs/Inventory/Forms/ICIssue.md`, `ICRecR.md` | `vietnamese/phan-he-quan-ly-kho/` | — | — |
| Kho — Điều chuyển | `AI_Docs/Inventory/Forms/ICTransfer.md` | `vietnamese/phan-he-quan-ly-kho/` | — | — |
| Import Excel (toàn cục) | `AI_Docs/SmartBooks/Forms/ImportTool.md` | *(xuất hiện trong nhiều phân hệ)* | — | — |
| Tiện ích | `AI_Docs/GL/Forms/DeleteImportList.md` | `Document/GitBook_HDSD_TT99/pages/71-tien-ich.md` | — | — |
| Hóa đơn điện tử | `AI_Docs/EInvoice/Forms/` | `Document/GitBook_HDSD_TT99/pages/72-hoa-don-dien-tu.md` | — | — |

> **Gốc thư mục:**
> - AI_Docs: `E:\Github\SMB48\`
> - HDSD: `E:\Github\smb-docs-md\smartbooks-windows-guideline\`
> - GitBook pages: `E:\Github\SMB48\Document\GitBook_HDSD_TT99\pages\`

---

## Entries — Thay đổi cần cập nhật HDSD

---

### [2026-06] Import Excel — Hệ thống cảnh báo vàng/đỏ (batch validation)

**Status:** `pending`

**Tóm tắt thay đổi cho người dùng:**
- Trước: hệ thống kiểm tra từng dòng khi import, lỗi chỉ hiện sau khi đã ghi một phần.
- Sau: hệ thống kiểm tra **toàn bộ số chứng từ trong file trước** khi ghi bất kỳ dòng nào. Kết quả hiển thị bằng màu trên lưới: **đỏ = chặn**, **vàng = cảnh báo cho phép tiếp tục**.

**Các trường hợp sinh màu:**

| Màu | Nguyên nhân | Xử lý |
|-----|-------------|-------|
| Vàng | Chứng từ đang **Hold** — sẽ bị ghi đè | Xác nhận kỹ trước khi nhấn Import |
| Vàng | Số chứng từ không khớp kỳ trong ngày chứng từ | Kiểm tra lại mã + ngày trong Excel |
| Đỏ | Chứng từ đã **Released** | Vào phân hệ → Unrelease → chạy lại |
| Đỏ | Đã có bút toán GL ghi sổ liên quan | Xóa bút toán GL trước |
| Đỏ | Đã có dữ liệu AR/AP liên quan | Xóa liên kết AR/AP trước |
| Đỏ | Tài khoản không hợp lệ / không thuộc phân hệ | Sửa trong file Excel |
| Đỏ | Mã KH/NCC không khớp tên trong danh mục | Sửa mã hoặc tên trong Excel |

**Phân hệ bị ảnh hưởng:** CA, AR, Kho (ICIssue / ICRecR / ICAdjustment / ICTransfer). AP đã có từ trước.

**AI_Docs chi tiết:**
- `E:\Github\SMB48\AI_Docs\SmartBooks\Forms\ImportTool.md` — §6.2 `AddExactRefNbrStatus`, §6.7 batch check + `GetOutputDeleteBlockReasons`

**HDSD cần cập nhật:**
- `vietnamese/phan-he-ke-toan-phai-thu/phan-muc-nhap-lieu.md` — section Import Excel
- `vietnamese/phan-he-tien-mat/phan-muc-nhap-lieu.md` — section Import Excel
- `vietnamese/phan-he-quan-ly-kho/` — mọi trang có Import Excel
- `Document/GitBook_HDSD_TT99/pages/71-tien-ich.md` — nếu có đề cập Import

**Nội dung cụ thể cần thêm vào HDSD:**
1. Bảng mã màu cảnh báo (vàng/đỏ) với từng nguyên nhân và hướng xử lý.
2. Quy trình: hệ thống kiểm tra toàn bộ trước → nếu có đỏ dừng hẳn → sửa → chạy lại.
3. Ghi rõ: chứng từ sau import ở trạng thái Hold, cần Ghi sổ riêng.
4. Cột "Thông tin lỗi/cảnh báo" trên lưới — đọc cột này để biết lý do cụ thể từng dòng.

---

### [2026-06] Import Excel CA — Mapping cột mới (UOM, Qty, Cost Center...)

**Status:** `pending`

**Tóm tắt thay đổi cho người dùng:**
Template Excel import CA (Phiếu thu / Phiếu chi / Ngân hàng thu / Ngân hàng chi) có thêm các cột mới.

**Cột mới trong template:**

| Cột Excel | Ý nghĩa | Ghi chú |
|-----------|---------|---------|
| UOM | Đơn vị tính | Phải tồn tại trong danh mục kho nếu nhập |
| Qty | Số lượng | Dùng kèm UOM |
| Unit Price | Đơn giá | |
| Before Tax Amount | Tiền trước thuế | |
| Invoice Form | Ký hiệu hóa đơn | |
| Cost Center | Mã trung tâm chi phí | |
| Job Center | Mã vụ việc | |
| Profit Center | Mã lợi nhuận | |

**Lưu ý:** Loại tiền (`CuryID`) lấy từ form header — **không đọc từ file Excel**.

**AI_Docs chi tiết:**
- `E:\Github\SMB48\AI_Docs\SmartBooks\Forms\ImportTool.md` — §6.3 CA forms

**HDSD cần cập nhật:**
- `vietnamese/phan-he-tien-mat/phan-muc-nhap-lieu.md` — cập nhật mô tả template Excel + các cột mới

---

### [2026-06] Import Excel — Chỉnh sửa trực tiếp trên lưới trước khi import

**Status:** `pending`

**Tóm tắt thay đổi cho người dùng:**
Sau khi tải file Excel, người dùng có thể **sửa trực tiếp dữ liệu trên lưới** (ví dụ: sửa ngày, số tiền, mã tài khoản) thay vì phải quay lại sửa file Excel rồi tải lại. Sau khi sửa, hệ thống tự kiểm tra lại và cập nhật cột cảnh báo.

**Ngoại lệ:** Cột "Thông tin lỗi/cảnh báo" là read-only — không sửa được.

**AI_Docs chi tiết:**
- `E:\Github\SMB48\AI_Docs\SmartBooks\Forms\ImportTool.md` — §4 (grid edit + re-validate)

**HDSD cần cập nhật:**
- Tất cả trang có section Import Excel: thêm 1 bullet mô tả tính năng sửa trực tiếp trên lưới.

---

### [2026-06] Kho — Cảnh báo & tự động phân bổ chi phí (Nhập kho NVL / ICRecR1)

**Status:** `done` (2026-06-16)

**Tóm tắt thay đổi cho người dùng:**
Khi lưu phiếu nhập kho NVL có phân bổ chi phí, hệ thống chủ động kiểm tra để tổng chi phí khai báo (tab Mã chi phí khác) luôn khớp với tổng đã phân bổ vào giá vốn (tab Phân bổ chi phí).

**Các trường hợp:**

| Thao tác | Hành vi |
|----------|---------|
| Phiếu Chưa ghi sổ (Hold) + nhấn Lưu, tab Phân bổ chi phí đã có dữ liệu | Tự động **Tính** lại và lưu phần phân bổ theo số liệu mới nhất |
| Lưu tab Mã chi phí khác khi tổng tiền thay đổi | Cảnh báo "Số tiền phân bổ cũ và hiện tại khác nhau…"; chọn **Có** → lưu + nhảy sang tab Phân bổ chi phí; **Không** → hủy lưu |
| Lưu tab Phân bổ chi phí khi tổng không khớp tab Mã chi phí khác | **Chặn lưu**, yêu cầu nhấn **Tính** để phân bổ lại |

**AI_Docs chi tiết:**
- `E:\Github\SMB48\SmartBooks.Inventory\UI\ICRecR1.vb` — `AutoRecalcAllocationOnSave`, `IsAllocationTotalMatched`, `btnSaveICRecAdd_Click`, `btnSaveICRecAddDetail_Click`

**HDSD đã cập nhật:**
- `vietnamese/phan-he-quan-ly-kho/nhap-chung-tu-input.md` — section Nhập kho nguyên vật liệu
- (repo SMB48) `Document/GitBook_HDSD_TT99/pages/60-in-nhap-lieu.md` + `full.md`

---

## Template thêm entry mới

```markdown
### [YYYY-MM] Tên chức năng — Mô tả ngắn thay đổi

**Status:** `pending`

**Tóm tắt thay đổi cho người dùng:**
[Mô tả bằng ngôn ngữ kế toán viên: trước làm gì, sau làm gì khác]

**AI_Docs chi tiết:**
- `E:\Github\SMB48\AI_Docs\<Module>\Forms\<Form>.md` — §X.Y tên section

**HDSD cần cập nhật:**
- `<đường dẫn tương đối từ smartbooks-windows-guideline>` — section cụ thể

**Nội dung cụ thể cần thêm/sửa trong HDSD:**
1. [Bullet cụ thể]
2. [...]
```

---

## Quy tắc dùng file này

- **Khi có thay đổi code ảnh hưởng UI/luồng:** thêm entry mới với `Status: pending`.
- **Khi Antigravity đã cập nhật xong:** đổi thành `Status: done` + ghi ngày.
- **Không xóa entry** đã `done` — giữ lại để trace lịch sử.
- **Luôn link AI_Docs cụ thể** — không ghi chung chung "xem AI_Docs".
- **Ghi đường dẫn tương đối** từ thư mục gốc `E:\Github\SMB48\` và `E:\Github\smb-docs-md\smartbooks-windows-guideline\`.
