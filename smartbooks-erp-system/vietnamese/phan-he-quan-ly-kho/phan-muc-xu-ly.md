# Phân mục xử lý — Phân hệ Quản lý kho

Phân mục này gồm các bước duyệt, xác nhận và ghi sổ để cập nhật chính thức các phát sinh vào tồn kho và giá vốn.

---

### Ghi sổ / Khóa kỳ (Post Transactions — Closing Period)

**Phạm vi áp dụng:** Ghi sổ các chứng từ kho trong kỳ để cập nhật chính thức tồn kho và làm cơ sở tính giá vốn; khóa kỳ để chốt số liệu.

Vào **Menu → Quản lý kho → Ghi sổ / Khóa kỳ**. Chọn **Kỳ** cần ghi sổ, kiểm tra danh sách chứng từ, sau đó thực hiện ghi sổ. Sau khi khóa kỳ, các chứng từ trong kỳ không còn sửa được.

> **Lưu ý:** Chỉ ghi sổ khi đã hoàn tất kiểm tra chứng từ trong kỳ; việc khóa kỳ ảnh hưởng đến toàn bộ báo cáo tồn kho và giá vốn.

---

### Duyệt yêu cầu xuất/chuyển kho (IR Approval)

**Phạm vi áp dụng:** Phê duyệt các phiếu yêu cầu (IR) đang chờ. Vào **Menu → Quản lý kho → Duyệt yêu cầu**, lọc và chọn phiếu, nhấn **Duyệt** hoặc **Từ chối**. IR đã duyệt mới tạo được phiếu chuyển kho.

---

### Duyệt kiểm kho (Stock Check Approval)

**Phạm vi áp dụng:** Phê duyệt các phiếu kiểm kho. Sau khi duyệt, hệ thống tự sinh phiếu điều chỉnh (AJ) cho phần chênh lệch. Vào **Menu → Quản lý kho → Duyệt kiểm kho**, lọc, chọn phiếu, nhấn **Duyệt** hoặc **Từ chối**.

---

### Xác nhận chuyển kho (Stock Transfer Confirm)

**Phạm vi áp dụng:** Kho đến xác nhận đã nhận hàng để hoàn tất ghi tăng tồn ở kho nhận đối với các phiếu chuyển kho.

Vào **Menu → Quản lý kho → Xác nhận chuyển kho**. Đặt điều kiện lọc, chọn phiếu cần xác nhận, kiểm tra số lượng nhận thực tế rồi **Xác nhận**.

> **Lưu ý:** Trước khi xác nhận, tồn ở kho đến chưa tăng. Đây là bước bắt buộc để hoàn tất luồng chuyển kho.

---

### Báo cáo toàn bộ phát sinh (All of Transactions Inventory)

**Phạm vi áp dụng:** Tổng hợp toàn bộ phát sinh nhập/xuất/chuyển trong kỳ để kiểm tra, đối chiếu. Có hai phiên bản: có giá vốn và không giá vốn (nocost) để xem nhanh khi chưa tính giá.

Đặt điều kiện (kỳ, kho, mặt hàng) và **Xem**; dùng **Xuất Excel** để kết xuất.
