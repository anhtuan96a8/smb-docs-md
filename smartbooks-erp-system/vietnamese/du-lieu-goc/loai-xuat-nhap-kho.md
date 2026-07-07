# Loại xuất/nhập kho (Movement Type)

**Nghiệp vụ áp dụng:** Khai báo các loại nghiệp vụ nhập/xuất/chuyển kho để phân loại chi tiết và cấu hình hành vi khi lập phiếu kho. Mỗi loại gắn với một **nhóm nghiệp vụ kho chuẩn** (Tran Type) và quyết định có ghi sổ sang kế toán hay không.

> _Ảnh minh họa: chờ cung cấp._

Để khai báo loại xuất/nhập kho:

1. Vào **Menu → Dữ liệu gốc → Loại xuất/nhập kho**.
2. Nhấn **Thêm mới**, nhập **Mã loại**, **Tên** (VN/EN/KR), chọn **Nhóm nghiệp vụ (Tran Type)**.
3. Đặt cờ **Mặc định** và **Ghi sổ sang kế toán** nếu cần, rồi **Lưu**.

### Giải thích các trường chính

- **Mã loại:** Mã định danh của loại nghiệp vụ, bắt buộc, chỉ gồm chữ A–Z và số 0–9, viết hoa. Là khóa nhận diện nên không nên sửa sau khi đã phát sinh phiếu.
- **Tên (VN/EN/KR):** Tên hiển thị theo ngôn ngữ. Tên tiếng Việt bắt buộc; tên tiếng Anh và tiếng Hàn tùy chọn.
- **Nhóm nghiệp vụ (Tran Type):** Nhóm nghiệp vụ kho chuẩn mà loại này thuộc về (R1–R4, S1–S4, TS, LM, AJ), bắt buộc. Chỉ nhận các giá trị chuẩn trong danh sách.
- **Mặc định:** Loại được chọn sẵn khi lập phiếu. Trong cùng một nhóm nghiệp vụ chỉ có một loại mặc định; khi bật một dòng thì các dòng khác cùng nhóm tự bỏ mặc định. Tùy chọn.
- **Ghi sổ sang kế toán (Post to accounting):** Quyết định chứng từ thuộc loại này có sinh bút toán sang sổ kế toán (GL) hay không. Tùy chọn.
- **Đang áp dụng:** Chỉ loại đang áp dụng mới hiển thị để chọn khi lập phiếu. Tùy chọn.

### Các nút chức năng

- **Thêm mới:** Tạo một loại nghiệp vụ mới.
- **Xem:** Xem chi tiết dòng đang chọn.
- **Sửa:** Chỉnh sửa dòng đang chọn.
- **Sao chép:** Tạo dòng mới dựa trên một dòng có sẵn (phải nhập mã mới).
- **Xóa:** Xóa dòng đang chọn.
- **Xóa nhiều:** Xóa các dòng đã tick chọn.
- **Lưu:** Ghi lại thông tin trong cửa sổ nhập liệu.
- **Xuất Excel:** Kết xuất danh sách hiện có ra tệp Excel.

> Không thể xóa một loại nghiệp vụ khi đã có phiếu nhập/xuất/chuyển/điều chỉnh kho sử dụng loại đó; hệ thống sẽ chặn thao tác. Khi loại đã phát sinh giao dịch, một số trường sẽ bị khóa để giữ toàn vẹn dữ liệu.

### Nhóm nghiệp vụ chuẩn

- **R1–R4:** Nhập kho (R1 nhập mua, R2 nhập từ sản xuất, R3 nhập khác, R4 trả lại nhà cung cấp).
- **S1–S4:** Xuất kho (S1 xuất NVL cho sản xuất, S2 xuất bán, S3 xuất khác, S4 hàng bán trả lại).
- **TS:** Chuyển kho. **LM:** Đổi LOT. **AJ:** Điều chỉnh kho.

### Danh mục loại xuất/nhập kho đang dùng

**Nhập mua (R1)**

- R101 — Nhập hàng mua
- R102 — Thuê ngoài gia công
- R103 — Nhập miễn phí từ NCC
- R104 — Nhập bù hàng NG thay thế
- R105 — Nhập NVL về gia công
- R106 — Nhập phế liệu từ nhà gia công
- R111 — Nhập hàng mua (nhập khẩu) — *mặc định, ghi sổ kế toán*
- R113 — Nhập miễn phí từ NCC (nhập khẩu) — *ghi sổ kế toán*

**Nhập từ sản xuất (R2)**

- R201 — Nhập từ sản xuất — *mặc định*

**Nhập khác (R3)**

- R301 — Nhập vật tư tiêu hao đã xuất ra SX quay lại kho
- R302 — Nhập NVL đã xuất ra SX quay lại kho
- R303 — Nhập kho khác — *mặc định*
- R304 — Nhập kho từ tháo dỡ
- R305 — Nhập hàng bổ sung LOT

**Trả lại nhà cung cấp (R4)**

- R401 — Trả lại NCC (cấn trừ công nợ) — *mặc định*
- R402 — Trả hàng (chờ thay thế)

**Xuất NVL cho sản xuất (S1)**

- S101 — Xuất NVL cho sản xuất — *mặc định*

**Xuất bán (S2)**

- S201 — Xuất kho bán hàng — *mặc định*
- S202 — Xuất bù (đổi hàng NG)
- S203 — Xuất hàng mẫu (có công nợ)
- S204 — Xuất hàng nhận gia công — *ghi sổ kế toán*
- S205 — Xuất bán phế — *ghi sổ kế toán*

**Xuất khác (S3)**

- S301 — Xuất hàng tiêu hao — *mặc định*
- S302 — Xuất NVL thêm cho sản xuất
- S303 — Xuất tiêu hủy
- S304 — Xuất kho để tháo dỡ
- S305 — Xuất kho khác
- S306 — Xuất hàng mẫu

**Hàng bán trả lại (S4)**

- S401 — Hàng bán trả lại (chờ thay thế)
- S402 — Hàng bán trả lại (bù trừ công nợ) — *mặc định*

**Chuyển kho (TS)**

- TS01 — Chuyển kho vật lý — *mặc định*
- TS02 — Chuyển kho (Kiểm tra → Đạt)
- TS03 — Chuyển kho (Đạt → Kiểm tra)
- TS04 — Chuyển kho (Đạt → Không đạt)
- TS05 — Chuyển kho (Không đạt → Đạt)
- TS06 — Trả gia công (chờ thay thế)
- TS07 — Nhận từ gia công (hàng thay thế)
- TS08 — Đổi LOT thùng
- TS09 — Đổi mã hàng
- TS10 — Đổi Lot No

**Đổi LOT (LM)**

- LM01 — Đổi LOT No (ERP) — *mặc định*

**Điều chỉnh kho (AJ)**

- AJ01 — Điều chỉnh tăng do đếm kho — *mặc định*
- AJ02 — Điều chỉnh giảm do đếm kho
- AJ03 — (A) Điều chỉnh số lượng — *không áp giá vốn, không lên GL*
- AJ04 — (A) Điều chỉnh số tiền — *không áp giá vốn, có lên GL*

> **Lưu ý:** Một nhóm nghiệp vụ có thể có nhiều loại nhưng chỉ một loại **mặc định** (tự chọn khi lập phiếu). Cờ **Ghi sổ sang kế toán** quyết định chứng từ loại đó có sinh bút toán GL hay không. Ánh xạ tài khoản đi kèm đặt ở **Cấu hình nhóm hàng** (theo nhóm hàng + kho + loại nghiệp vụ).
