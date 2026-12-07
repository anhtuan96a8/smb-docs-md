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

**Status:** `done` (2026-12-07)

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

**HDSD đã cập nhật (2026-12-07):**
- `vietnamese/phan-he-ke-toan-phai-thu/phan-muc-nhap-lieu.md` — mục mới "Kiểm tra dữ liệu khi nhập nhiều chứng từ từ Excel"
- `vietnamese/phan-he-tien-mat/phan-muc-nhap-lieu.md` — mục mới "Kiểm tra dữ liệu khi nhập nhiều chứng từ từ Excel"
- `vietnamese/phan-he-quan-ly-kho/nhap-chung-tu-input.md` — bổ sung "Lưu ý khi thao tác" vào mục "Quy tắc kiểm tra khi nhập từ Excel" (dữ liệu AP, cột lỗi/cảnh báo, sửa trên lưới, Chưa ghi sổ)
- `english/account-receivable-module/input-section.md`, `english/cash-management-module/input-section.md`, `english/inventory-management-module/voucher-input.md` (mục k), `english/system-settings.md`
- `korean/account-receivable-module/input-section.md`, `korean/cash-management-module/input-section.md`, `korean/inventory-management-module/voucher-input.md` (mục k), `korean/system-settings.md`
- Không làm: `Document/GitBook_HDSD_TT99/pages/71-tien-ich.md` (nằm trong repo SMB48, ngoài phạm vi repo này).
- Theo code: dòng "Mã KH/NCC không khớp tên" đang bị comment trong `Validate_CA_ReadexcelFile`, không viết; chứng từ đã có bút toán GL (CA/AR) và dữ liệu AR/AP (kho) chỉ báo lỗi khi bấm Nhập liệu, không tô đỏ trên lưới — HDSD viết theo đúng hành vi này.

---

### [2026-06] Import Excel CA — Mapping cột mới (UOM, Qty, Cost Center...)

**Status:** `done` (2026-12-07)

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

**HDSD đã cập nhật (2026-12-07):**
- `vietnamese/phan-he-tien-mat/phan-muc-nhap-lieu.md` — mục mới "Nhập chi tiết phiếu thu / phiếu chi từ Excel"
- `english/cash-management-module/input-section.md` — "Importing Receipt / Payment Detail Lines from Excel"
- `korean/cash-management-module/input-section.md` — "Excel에서 입금 / 출금 전표 상세 가져오기"
- Đối chiếu code (`CAPayment/CAReceipt/CABankPayment/CABankReceipt.ImportExcel`): cột thực tế là `Quantity` (không phải `Qty`); `Unit Price` là đơn giá quy đổi, `Cury Unit Price` là đơn giá nguyên tệ; **không có** cột `Before Tax Amount`; `Invoice Form` chỉ được đọc ở Thu tiền / Thu ngân hàng và file mẫu không có cột này ⇒ HDSD không ghi hai cột đó. Tỷ giá đọc từ cột `Cury Rate`.

---

### [2026-06] Import Excel — Chỉnh sửa trực tiếp trên lưới trước khi import

**Status:** `done` (2026-12-07)

**Tóm tắt thay đổi cho người dùng:**
Sau khi tải file Excel, người dùng có thể **sửa trực tiếp dữ liệu trên lưới** (ví dụ: sửa ngày, số tiền, mã tài khoản) thay vì phải quay lại sửa file Excel rồi tải lại. Sau khi sửa, hệ thống tự kiểm tra lại và cập nhật cột cảnh báo.

**Ngoại lệ:** Cột "Thông tin lỗi/cảnh báo" là read-only — không sửa được.

**AI_Docs chi tiết:**
- `E:\Github\SMB48\AI_Docs\SmartBooks\Forms\ImportTool.md` — §4 (grid edit + re-validate)

**HDSD cần cập nhật:**
- Tất cả trang có section Import Excel: thêm 1 bullet mô tả tính năng sửa trực tiếp trên lưới.

**HDSD đã cập nhật (2026-12-07):**
- VN: `cai-dat-he-thong.md` (mục Nhập liệu từ Excel) đã có sẵn nội dung, không sửa; thêm bullet trong 3 trang AR / CA / kho như entry "cảnh báo vàng/đỏ" ở trên.
- EN: `system-settings.md`, `account-receivable-module/input-section.md`, `cash-management-module/input-section.md`, `inventory-management-module/voucher-input.md`
- KR: `system-settings.md`, `account-receivable-module/input-section.md`, `cash-management-module/input-section.md`, `inventory-management-module/voucher-input.md`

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

### [2026-12] Thuế nhập khẩu, Nguồn gốc TSCĐ, thanh lý, cảnh báo tiền mặt 5 triệu, Kiểm tra cuối kỳ

**Status:** `done` (2026-12-06 bản VN; 2026-12-07 bản EN / KR)

**Tóm tắt thay đổi cho người dùng:**
- Hóa đơn nhà cung cấp và phiếu nhập kho nguyên vật liệu có tab **Thuế nhập khẩu**.
- Thẻ TSCĐ / CCDC có tab **Nguồn gốc**: gắn chứng từ, chia nhiều thẻ, Đưa vào sử dụng, đối chiếu.
- Thanh lý: CCDC được để trống TK DT-CP; bỏ ghi sổ trả tài sản về trạng thái trước thanh lý.
- Phiếu chi tiền mặt cảnh báo mua hàng từ 5 triệu cùng nhà cung cấp, cùng ngày.
- Màn mới **Tiện ích > Kiểm tra cuối kỳ**.

**AI_Docs chi tiết:**
- `AI_Docs/AP/Forms/APVoucher.md` — §2.8, §2.9
- `AI_Docs/Inventory/Forms/ICRecR1.md` — Thuế nhập khẩu
- `AI_Docs/FA/Forms/FAAsset.md`, `FADisposal.md`
- `AI_Docs/CA/Forms/CAPayment.md` — cảnh báo 5 triệu
- `AI_Docs/Useful/Forms/PeriodEndCheck.md`

**HDSD đã cập nhật (vietnamese/):**
- `phan-he-ke-toan-phai-tra/phan-muc-nhap-lieu.md`, `phan-muc-bao-cao-reports.md`
- `phan-he-quan-ly-kho/nhap-chung-tu-input.md`
- `phan-he-tien-mat/phan-muc-nhap-lieu.md`
- `phan-he-tai-san-co-dinh/phan-muc-cai-dat.md`, `phan-muc-nhap-lieu.md`
- `phan-he-tien-ich/12.9-kiem-tra-cuoi-ky.md` (trang mới) + `SUMMARY.md`
- Ảnh `.gitbook/assets/*-importtax-*`, `ca-input-cash5m-01`, `fa-source-*`, `fa-disposal-02`, `util-periodend-*` — chụp từ DB test. Đã thay hết ảnh có tên NCC thật (xem mục "Bổ sung chi tiết + ảnh" bên dưới); `fa-source-01`, `-06` đã che cột Đối tượng thành NCC-MAU.

**HDSD đã cập nhật (english/ và korean/, 2026-12-07):**
- `account-payable-module/input-section.md` — mục Thuế nhập khẩu (Import tax / 수입세)
- `account-payable-module/reports-section.md` — ghi chú hóa đơn nhập khẩu trên bảng kê mua vào
- `inventory-management-module/voucher-input.md` — tab Thuế nhập khẩu ở mục a)
- `cash-management-module/input-section.md` — cảnh báo mua hàng từ 5 triệu trả tiền mặt
- `fixed-asset-management/setup-section.md` — Nguồn gốc thẻ / Đưa vào sử dụng (mục mới cuối trang)
- `fixed-asset-management/input-section.md` — để trống TK DT-CP, bỏ ghi sổ phiếu thanh lý
- Trang mới: `english/utilities-module/12.9-period-end-check.md`, `korean/utilities-module/12.9.md` + `SUMMARY.md` của EN và KR
- Tên nút / tab / cột lấy theo AppLanEN / AppLanKR (bảng `ImportTax`, `FASource`, `PeriodEndCheck`, `CAPayment`, `ICRec`, `MainMenu`).
- Ảnh dùng chung đường dẫn với bản VN (`../.gitbook/assets/...`) nhưng file ảnh **chưa có** trong `english/.gitbook/assets` và `korean/.gitbook/assets`: cần chép ảnh sang (hoặc chụp bản EN/KR) trước khi phát hành. 2026-12-07: đã có đủ ảnh trong `english/` và `korean/` (đa số chụp theo ngôn ngữ đó, xem dưới).

**Bổ sung 2026-12-07 (VN / EN / KR), mục Nguồn gốc thẻ TSCĐ / CCDC:**
- Thêm khối **Các trường hợp khác**: mua dùng ngay (Nợ 211x, không cần Đưa vào sử dụng), nguồn lẫn 241 + 211x, CCDC (153 → 242, phiếu nhập kho Nợ 153 không hiện), chứng từ trước ngày bắt đầu không hiện, chỉ chi nhánh đăng nhập, AP/CA thôi cập nhật nguyên giá thẻ, bỏ ghi sổ chứng từ nguồn ⇒ Đối chiếu nguồn "Không còn trên sổ cái", mục Kiểm tra cuối kỳ.
- Thêm bảng **Thông báo thường gặp** (16 dòng): chữ thông báo lấy đúng AppLan bảng `FASource` (`Err_*`), kèm nguyên nhân và cách xử lý.
- Không thêm heading mới (giữ nguyên số heading để anchor F1 EN/KR suy theo thứ tự không lệch).

**Bổ sung chi tiết + ảnh 2026-12-07 (VN / EN / KR), các tính năng mới đợt 12/2026:**
- Thuế NK trên hóa đơn NCC: ví dụ tờ khai 3 dòng (số liệu thật từ phần mềm), cách tính, bút toán theo ví dụ, nhập từ Excel (bảng 19 cột), cảnh báo VAT nhập 2 lần. Ảnh `ap-input-importtax-01..04`.
- Thuế NK trên phiếu nhập kho NVL: ví dụ 2 dòng, giá nhập kho sau thuế, nhập từ Excel. Ảnh `in-input-importtax-01`.
- Cảnh báo tiền mặt 5 triệu: ví dụ 2 phiếu cùng NCC cùng ngày, cách gom theo ngày hóa đơn / người nhận. Ảnh `ca-input-cash5m-01..02`.
- Thanh lý CCDC để trống TK DT-CP: ví dụ, câu hỏi xác nhận. Ảnh `fa-disposal-03..04`.
- **Tra MST** (mới viết) ở danh mục khách hàng + nhà cung cấp, bảng thông báo. Ảnh `ar-setup-taxlookup-01..02`.
- Kiểm tra cuối kỳ: cách đọc thẻ Lỗi / Cần xem / Đạt, ví dụ 4 mục. Ảnh `util-periodend-01..03` (chụp lại); mục TSCĐ lệch thẻ chỉ có ví dụ số giả, không ảnh (ảnh chụp lộ số dư thật).
- Ảnh chụp bằng app thật trên DB test local, **3 ngôn ngữ riêng** (mỗi bản một bộ ảnh cùng tên trong `.gitbook/assets` của nó), NCC/KH dùng tên mẫu (NCC-NK "SAMPLE TRADING CO., LTD", NCC-MAU "Công ty TNHH Thương mại Mẫu"); Tra MST dùng MST công khai 0100109106. Thay luôn các ảnh cũ có tên NCC thật (`ap-input-importtax-01/02`, `in-input-importtax-01`, `ca-input-cash5m-01`, `util-periodend-02`).
- Còn ảnh VN dùng tạm cho EN/KR: `fa-source-01..06`, `fa-disposal-02`, `util-periodend-04`. Ảnh `util-periodend-01/03` vẫn có số liệu DB test là bản sao dữ liệu khách (không có tên đối tác).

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
