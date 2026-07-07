# Thiết lập khách hàng con

**Nghiệp vụ áp dụng:** Khai báo quan hệ khách hàng thanh toán (cha) — khách hàng nhận hàng (con). Dùng khi một khách thanh toán nhưng giao hàng cho nhiều điểm nhận. Thiết lập này quyết định việc chép khách con khi tạo phiếu giao hàng (S2) từ đơn đặt bán.

> _Ảnh minh họa: chờ cung cấp._

Để thiết lập khách hàng con:

1. Vào **Menu → Dữ liệu gốc → Thiết lập khách hàng con**.
2. Nhấn **Thêm mới**.
3. Chọn **Khách hàng con** (F3) — điểm nhận hàng.
4. Chọn **Khách hàng thanh toán** (F3) — khách hàng cha chịu trách nhiệm thanh toán.
5. Nhập **Ghi chú** nếu cần, bật **Trạng thái hoạt động** và nhấn **Lưu**.

### Giải thích các trường chính

- **Khách hàng con:** điểm nhận hàng thuộc khách thanh toán; chọn bằng F3, bắt buộc. Khi sửa, trường này không cho đổi.
- **Tên khách hàng con:** tự điền theo mã khách con đã chọn (chỉ đọc).
- **Khách hàng thanh toán:** khách hàng cha chịu trách nhiệm thanh toán; chọn bằng F3, bắt buộc. Khi sửa, trường này không cho đổi.
- **Tên khách hàng thanh toán:** tự điền theo mã khách cha đã chọn (chỉ đọc).
- **Ghi chú:** diễn giải thêm cho quan hệ cha–con (tùy chọn).
- **Trạng thái hoạt động:** chỉ khách con đang hoạt động mới được áp dụng khi lập đơn.

### Các nút chức năng

- **Thêm mới:** mở form khai báo một quan hệ cha–con mới.
- **Sửa:** chỉnh sửa ghi chú/trạng thái của một dòng (không đổi được mã khách cha, khách con).
- **Xóa:** xóa một dòng quan hệ (có xác nhận).
- **Lưu:** ghi lại thiết lập.
- **Export:** kết xuất danh sách ra Excel.
- **F3:** mở danh sách khách hàng để tra cứu và chọn cho ô khách con hoặc khách thanh toán.

### Lưu ý

> Khách hàng thanh toán và khách hàng con phải khác nhau; hệ thống không cho khai báo hai mã trùng nhau trên cùng một dòng.

> Cần thiết lập quan hệ cha–con **trước khi** lập đơn đặt bán để phiếu giao hàng, đóng gói và in đi đúng khách con.

> **Liên kết phân hệ:** Khi tạo phiếu giao hàng (S2) từ đơn đặt bán, hệ thống chép khách thanh toán và khách con theo thiết lập này.
