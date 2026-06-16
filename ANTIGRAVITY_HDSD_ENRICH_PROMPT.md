# Prompt: Làm giàu HDSD SmartBooks — Lượt 2 (Chi tiết nghiệp vụ + Cảnh báo hệ thống)

## Bối cảnh

Lượt 1 (ANTIGRAVITY_HDSD_PROMPT.md) đã hoàn thành — cấu trúc format, nested bullets, và bối cảnh nghiệp vụ cơ bản cho từng màn hình.

**Lượt 2 này** bổ sung chiều sâu:
- Mô tả chính xác các cảnh báo, ràng buộc, và trường hợp đặc biệt mà hệ thống xử lý
- Ví dụ dựa trên dữ liệu trong ảnh màn hình (ưu tiên tuyệt đối)
- Hướng dẫn chi tiết từng bước, không bỏ sót edge case

---

## Nguồn tài liệu — Thứ tự ưu tiên

### 1. Ảnh màn hình (QUAN TRỌNG NHẤT)
Mỗi trang HDSD có ảnh nhúng dạng `<img src="../assets/...">` hoặc `![](.gitbook/assets/...)`.  
**Bắt buộc:** đọc dữ liệu từ ảnh (số chứng từ, tài khoản, số tiền, tên khách hàng/nhà cung cấp, trạng thái hiển thị) → dùng chính xác các giá trị đó cho ví dụ và mô tả trường.  
Chỉ tự sinh ví dụ khi section không có ảnh.

### 2. AI_Docs — tài liệu kỹ thuật từng form
Thư mục: `E:\Github\SMB48\AI_Docs\`

```
AI_Docs/
├── GL/Forms/         ← JournalTrans.md, PostTransaction.md, UnReleaseForm.md, ...
├── AP/Forms/         ← APVoucher.md, frmImportPreview.md, ...
├── AR/Forms/         ← ARInvoice.md, ...
├── CA/Forms/         ← CAPayment.md, CAReceipt.md, ...
├── FA/Forms/         ← ...
├── Inventory/Forms/  ← ICIssue.md, ICRecR.md, ICAdjustment.md, ...
├── SmartBooks/Forms/ ← ImportTool.md (Import Excel toàn cục)
└── General/          ← PublicFunction_ExcelImport.md
```

AI_Docs chứa: validation rules, logic nghiệp vụ, trạng thái chứng từ, các lỗi đã xử lý — **nguồn chuẩn cho mọi chi tiết kỹ thuật nghiệp vụ**.

### 3. Trang HDSD hiện tại
- GitBook pages: `E:\Github\SMB48\Document\GitBook_HDSD_TT99\pages\`
- Docsify pages: `E:\Github\smb-docs-md\smartbooks-windows-guideline\vietnamese\`

Đọc trang HDSD hiện tại → xác định những gì đã có → **chỉ làm giàu thêm, không xóa nội dung đúng**.

---

## Nguyên tắc làm giàu nội dung

### A. Cảnh báo và ràng buộc hệ thống

Đây là nội dung **quan trọng nhất cần bổ sung**. Với mỗi màn hình, phải mô tả:

#### Mã màu trạng thái trên lưới Import

Khi dùng chức năng Import Excel, hệ thống hiển thị kết quả kiểm tra bằng màu:

| Màu | Ý nghĩa | Hành động |
|-----|---------|-----------|
| **Đỏ** (nền đỏ, chữ vàng) | Lỗi — chặn import | Phải sửa trước khi có thể nhập |
| **Vàng** (nền vàng, chữ đen) | Cảnh báo — cho phép import nhưng cần chú ý | Xem xét kỹ trước khi nhập |

**Các trường hợp sinh cảnh báo VÀNG (Warning):**
- Chứng từ đang ở trạng thái **Hold** — sẽ bị ghi đè khi import. Hệ thống cảnh báo để kế toán xác nhận trước khi tiếp tục.
- Số chứng từ trong file Excel **không khớp kỳ kế toán** (ví dụ: mã chứng từ chứa tháng 03 nhưng ngày chứng từ là tháng 04).

**Các trường hợp sinh lỗi ĐỎ (Error — chặn import):**
- Chứng từ đã ở trạng thái **Released (đã ghi sổ)** — phải Unrelease trước khi import lại.
- Chứng từ đã có **bút toán GL liên quan đã ghi sổ** — phải xóa bút toán GL trước.
- Chứng từ đã có **dữ liệu AR hoặc AP liên quan** — phải xóa liên kết AR/AP trước.
- Tài khoản kế toán không tồn tại hoặc không thuộc phân hệ được phép.
- Mã khách hàng / nhà cung cấp không khớp với tên trong danh mục.
- Loại chứng từ (TranType) không hợp lệ cho phân hệ.

**Quy trình kiểm tra batch (toàn bộ file trước khi import):**

> Với phân hệ Kho và CA/AR: hệ thống kiểm tra **toàn bộ danh sách số chứng từ** trong file Excel *trước khi* bắt đầu import — không phải từng dòng một. Nếu có bất kỳ lỗi đỏ nào → dừng toàn bộ, không import dòng nào. Kế toán phải sửa file và chạy lại.

#### Ràng buộc trạng thái chứng từ (áp dụng mọi phân hệ)

| Trạng thái | Sửa được? | Xóa được? | Ghi chú |
|------------|-----------|-----------|---------|
| **Hold** | Có | Có | Chứng từ mới lưu, chưa ghi sổ |
| **Released** | Không | Không (phải Unrelease trước) | Đã ghi sổ GL |
| **Cancelled** | Không | Không | Đã hủy |

### B. Quy trình từng bước — Chi tiết hơn lượt 1

Với mỗi màn hình, viết quy trình **theo đúng thứ tự thao tác** trên giao diện:

**Ví dụ đúng (GL — Bút toán tổng hợp):**
```markdown
1. Nhấn **Thêm mới** — số tham chiếu tự điền `<NEW>`.
2. Chọn **Loại tiền**: mặc định VND (tỷ giá 1.00); chọn USD/EUR nếu giao dịch ngoại tệ — tỷ giá tự lấy từ bảng tỷ giá ngày chứng từ.
3. Nhập **Diễn giải** (ít nhất 1 trong 3 ngôn ngữ VN/EN/KR).
4. Nhập từng dòng định khoản vào lưới: chọn TK Nợ → TK Có → số tiền.
5. Nhấn **Lưu** — chứng từ ở trạng thái Hold.
6. Vào **Xử lý → Ghi sổ nhiều chứng từ** để ghi sổ hàng loạt.
```

**Sai (quá chung chung):**
```markdown
1. Điền thông tin header.
2. Nhập chi tiết.
3. Lưu.
```

### C. Validation — Những gì hệ thống tự kiểm tra

Mỗi màn hình có validation riêng. Khai thác từ AI_Docs, dịch sang ngôn ngữ người dùng:

**Mẫu viết:**
```markdown
> **Hệ thống tự kiểm tra khi Lưu:**
> - Tổng Nợ phải bằng tổng Có — nếu lệch, hệ thống báo lỗi và không cho lưu.
> - Ngày chứng từ phải thuộc kỳ kế toán đang mở — không thể nhập ngày vào kỳ đã đóng.
> - Mã tài khoản phải tồn tại và thuộc phân hệ được phép.
```

### D. Liên kết với màn hình / phân hệ khác

Với các chứng từ phát sinh tự động hoặc liên kết chéo module, ghi rõ:

```markdown
> **Liên kết phân hệ:** Phiếu thu (CA) phát sinh tự động từ Hóa đơn AR khi khách hàng thanh toán — không cần nhập thủ công nếu đã dùng chức năng **Thu tiền hóa đơn** trong AR.
```

---

## Chức năng ImportTool — Mẫu viết chi tiết

Đây là ví dụ cụ thể về độ sâu cần đạt được. Tìm section ImportTool trong HDSD và viết lại theo mẫu:

```markdown
### Nhập liệu từ Excel (Import Tool)

**Nghiệp vụ áp dụng:** Nhập hàng loạt chứng từ từ file Excel vào SmartBooks — thay thế cho nhập tay từng phiếu, phù hợp khi có nhiều chứng từ cùng loại cần xử lý trong một lần (ví dụ: nhập toàn bộ phiếu chi tháng từ file tổng hợp).

**Ví dụ:** *(Lấy từ ảnh nếu có; nếu không:)* Import 15 phiếu thu tháng 03/2026 cho phân hệ AR — file Excel gồm các cột: Số chứng từ, Ngày, Mã khách hàng, Số hóa đơn, Số tiền.

![Ảnh màn hình ImportTool](<đường dẫn>)

Để import chứng từ từ Excel:

1. Chọn **Phân hệ** (GL / AP / AR / CA / Kho) phù hợp với loại chứng từ cần import.
2. Nhấn **Tải file Excel** → chọn file đúng định dạng template.
3. Hệ thống đọc file và hiển thị danh sách dòng trên lưới — kiểm tra màu cảnh báo:
   - **Dòng nền vàng**: cảnh báo — chứng từ đang Hold (sẽ bị ghi đè) hoặc số chứng từ lệch kỳ.
   - **Dòng nền đỏ**: lỗi — chứng từ đã Released hoặc dữ liệu không hợp lệ. Phải sửa file trước khi import.
4. Với dòng cảnh báo vàng: đọc nội dung cột **Thông tin lỗi/cảnh báo** để biết lý do cụ thể. Nếu xác nhận muốn ghi đè, có thể tiếp tục.
5. Với dòng lỗi đỏ: **không thể import** — phải xử lý nguyên nhân trước:
   - Nếu chứng từ Released → vào phân hệ tương ứng, Unrelease chứng từ đó, sau đó chạy lại.
   - Nếu tài khoản sai → sửa trong file Excel và tải lại.
6. Sau khi không còn lỗi đỏ, nhấn **Import vào SmartBooks**.
7. Hệ thống xử lý theo lô — kiểm tra toàn bộ số chứng từ trước khi ghi. Nếu phát hiện lỗi ở bất kỳ chứng từ nào → dừng toàn bộ, không ghi dòng nào.
8. Hoàn tất: hệ thống thông báo số lượng chứng từ đã import thành công. Chứng từ được tạo ở trạng thái **Hold** — cần Ghi sổ riêng sau đó.

- **Các trường trên lưới Import:**
  - Thông tin lỗi/cảnh báo: Hiển thị kết quả kiểm tra từng dòng — đọc kỹ trước khi nhấn Import.
  - Các cột dữ liệu: Có thể sửa trực tiếp trên lưới nếu phát hiện sai sót nhỏ (ví dụ: sửa ngày, số tiền). Sau khi sửa, hệ thống tự kiểm tra lại và cập nhật cột cảnh báo.

- **Lưu ý khi thao tác:**
  - File Excel phải đúng template của từng phân hệ — tải template mẫu từ nút **Template** trên màn hình.
  - Tên sheet trong Excel phải khớp với mã phân hệ (GL → sheet tên `GL`, AP → sheet `AP`...).
  - Kỳ kế toán phải còn mở — không import được vào kỳ đã đóng.
  - Mã khách hàng / nhà cung cấp phải tồn tại trong danh mục và tên phải khớp.
  - UOM (đơn vị tính) nếu nhập phải có trong danh mục kho — nếu không hệ thống cảnh báo nhưng vẫn cho import.

> **Lưu ý:** Sau khi import thành công, chứng từ ở trạng thái **Hold**. Vào **Xử lý → Ghi sổ nhiều chứng từ** để ghi sổ hàng loạt.
```

---

## Quy trình làm từng file — Lượt 2

1. **Đọc file HDSD hiện tại** — xác định màn hình nào còn thiếu chi tiết, ví dụ chung chung, hoặc thiếu cảnh báo.
2. **Tìm AI_Docs tương ứng** — tra theo module và tên form (ví dụ: GL Input → `AI_Docs/GL/Forms/JournalTransNew.md`).
3. **Xem ảnh trong trang** — ghi nhận dữ liệu thực từ ảnh để dùng cho ví dụ.
4. **Trích xuất từ AI_Docs**: validation rules, trạng thái chứng từ, các lỗi đã gặp và cách xử lý.
5. **Dịch sang ngôn ngữ kế toán viên** — không dùng tên SP, tên form code, tên bảng SQL. Chỉ mô tả hành vi quan sát được.
6. **Bổ sung vào HDSD**:
   - Làm chi tiết quy trình từng bước (danh sách đánh số)
   - Thêm bảng cảnh báo / lỗi nếu chức năng có validation phức tạp
   - Thêm mục "Lưu ý khi thao tác" với edge cases thực tế
   - Cập nhật ví dụ từ ảnh nếu ảnh có dữ liệu cụ thể
7. **Kiểm tra**: không bịa thêm chức năng không có trong AI_Docs hoặc ảnh.

---

## Danh sách màn hình cần bổ sung chi tiết (ưu tiên)

### Tiện ích — Tất cả chức năng kiểm tra
- **Sắp xếp số chứng từ**: điều kiện chặn (còn chứng từ Released), phạm vi áp dụng (1 tháng, 1 phân hệ / lần), kết quả sau khi thực hiện.
- **Kiểm tra chứng từ**: loại lệch nào được phát hiện, cách đọc kết quả lưới.
- **Kiểm tra double chứng từ**: tiêu chí xác định "double", cách xử lý khi phát hiện.
- **Kiểm tra công nợ KH / NCC**: chênh lệch nào được báo, cách đối chiếu với chứng từ gốc.

### Import Excel — Tất cả phân hệ
File AI_Docs tham chiếu: `AI_Docs/SmartBooks/Forms/ImportTool.md`  
Bổ sung cho mọi trang HDSD có đề cập import:
- Mã màu cảnh báo (vàng/đỏ) và ý nghĩa từng loại.
- Quy trình batch check trước khi import (kiểm tra toàn bộ trước khi ghi bất kỳ dòng nào).
- Hành động cụ thể khi gặp từng loại lỗi.
- Ghi rõ chứng từ sau import ở trạng thái Hold, cần Ghi sổ riêng.

### GL — Ghi sổ nhiều chứng từ
- Điều kiện để chứng từ được ghi sổ (phải ở Hold, kỳ mở, tổng Nợ = Có).
- Chứng từ bị skip khi ghi sổ hàng loạt (ví dụ: đã Released, kỳ đóng).

### GL / AP / AR — Unrelease (Bỏ ghi sổ)
- Điều kiện để Unrelease được (không có chứng từ phụ thuộc đã Released ở module khác).
- Các trường hợp chặn Unrelease: phiếu thu AR đã được thanh toán, phiếu xuất kho đã phát sinh giá vốn GL...

### CA — Phiếu thu / Phiếu chi
- Phân biệt phiếu nhập tay vs. phiếu phát sinh từ AR (thanh toán hóa đơn).
- Ràng buộc số dư tài khoản tiền mặt / ngân hàng.

### Kho (Inventory) — Phiếu xuất / nhập / điều chuyển
- Kiểm tra tồn kho trước khi xuất (không cho xuất âm tồn nếu cấu hình chặn).
- Liên kết với GL: phiếu xuất kho sinh bút toán giá vốn tự động sau khi ghi sổ.

---

## Checklist lượt 2

- [ ] Mỗi màn hình có Import Excel: mô tả đủ mã màu cảnh báo (vàng/đỏ) và hành động tương ứng
- [ ] Quy trình từng bước đánh số, đúng thứ tự thao tác thực tế
- [ ] Ví dụ lấy từ ảnh màn hình (nếu ảnh có dữ liệu); ghi rõ nguồn nếu tự sinh
- [ ] Mô tả validation hệ thống tự kiểm tra ("Hệ thống tự kiểm tra khi Lưu...")
- [ ] Trường hợp đặc biệt / edge case được nêu rõ trong "Lưu ý khi thao tác"
- [ ] Liên kết phân hệ được ghi nếu chứng từ phát sinh tự động từ module khác
- [ ] Không có tên SP (`usp_`, `sp_`), tên form code, tên bảng SQL
- [ ] Mọi thông tin định khoản / validation đúng với AI_Docs — không bịa
- [ ] Không xóa nội dung đúng từ lượt 1
