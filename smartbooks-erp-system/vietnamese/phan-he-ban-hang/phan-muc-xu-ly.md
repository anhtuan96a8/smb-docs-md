# Phân mục xử lý — Phân hệ Bán hàng

Phân mục này gồm các bước trình duyệt, phê duyệt chứng từ và lập kế hoạch giao hàng. Đây là các thao tác chuyển trạng thái, không phải nhập liệu mới.

---

### Trình và duyệt đơn đặt bán (Submit / Approved)

**Phạm vi áp dụng:** Sau khi lập đơn đặt bán, người phụ trách trình đơn để cấp có thẩm quyền phê duyệt trước khi chuyển sang giao hàng. Bước này áp dụng khi doanh nghiệp bật quy trình duyệt cho đơn bán.

Các bước xử lý:

1. Mở đơn cần trình, nhấn **Trình (Submit)**. Đơn chuyển sang trạng thái chờ duyệt.
2. Người duyệt vào danh sách chờ, kiểm tra nội dung đơn.
3. Nhấn **Duyệt (Approve)** để chấp thuận hoặc **Từ chối (Reject)** kèm lý do.
4. Sau khi duyệt, đơn đủ điều kiện tạo phiếu giao hàng (S2).

> **Lưu ý:** Chỉ đơn ở trạng thái hợp lệ mới trình/duyệt được. Nút thao tác hiển thị theo quyền của người dùng (trình, duyệt, từ chối).

---

### Duyệt báo giá (SQ Approval)

**Phạm vi áp dụng:** Danh sách phê duyệt báo giá (Sale Quotation). Cho phép lọc và duyệt hàng loạt các báo giá đang chờ.

Vào **Menu → Bán hàng → Duyệt báo giá**. Màn hình hiển thị danh sách báo giá; lọc theo **Khoảng ngày**, **Trạng thái**, **Khách hàng**, **Kho (site)**, **Nhóm mặt hàng (class)**, **Mặt hàng**.

Các bước:

1. Đặt điều kiện lọc và nhấn **Tải lại** để hiển thị danh sách báo giá cần xử lý.
2. Chọn một hoặc nhiều báo giá.
3. Nhấn **Duyệt** hoặc **Từ chối / Hủy duyệt** tùy tình huống.

> **Lưu ý:** Có thể chọn nhiều mã khách hàng / mặt hàng qua danh sách F3 để lọc. Báo giá sau khi duyệt có thể sinh bảng giá bán và làm nguồn tạo đơn đặt bán.

---

### Kế hoạch xuất hàng ngày (Daily SOP)

**Phạm vi áp dụng:** Báo cáo/màn hình theo dõi kế hoạch xuất hàng theo ngày, tổng hợp dữ liệu đơn hàng và giao hàng để lập kế hoạch. Màn này chỉ xem và kết xuất, không tạo/sửa đơn.

Vào **Menu → Bán hàng → Daily SOP**. Chọn **Kho**, **Loại tiền** (mặc định VND), **Khách hàng**, **Mặt hàng** và khoảng thời gian, sau đó nhấn **Xem (Preview)** để hiển thị dữ liệu. Dùng **Xuất Excel** để kết xuất báo cáo nhiều sheet.

> **Lưu ý:** Nút Xem và Xuất Excel hiển thị theo quyền (CanView, CanExport) của người dùng.
