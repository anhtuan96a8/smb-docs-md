# Phân mục xử lý — Phân hệ Mua hàng

Phân mục này gồm các bước trình/duyệt chứng từ và lập kế hoạch nhu cầu vật tư. Đây là các thao tác chuyển trạng thái và tổng hợp kế hoạch, không phải nhập liệu mới.

---

### Trình đơn đặt mua (Submit)

**Phạm vi áp dụng:** Đưa đơn đặt mua vào quy trình duyệt. Áp dụng khi doanh nghiệp bật quy trình duyệt cho PO.

Mở đơn cần trình, nhấn **Trình (Submit)**; hoặc chọn nhiều đơn trong danh sách để trình hàng loạt. Đơn chuyển sang trạng thái chờ duyệt.

---

### Duyệt (Approved / PR Approval / PO Approval)

**Phạm vi áp dụng:** Phê duyệt phiếu yêu cầu mua hàng (PR) và đơn đặt mua (PO) đang chờ.

Vào **Menu → Mua hàng → Duyệt PR** hoặc **Duyệt PO**. Các bước:

1. Đặt điều kiện lọc (khoảng ngày, trạng thái, nhà cung cấp, mặt hàng) và **Tải lại**.
2. Chọn một hoặc nhiều phiếu cần xử lý.
3. Nhấn **Duyệt** hoặc **Từ chối / Hủy duyệt** kèm lý do khi cần.

> **Lưu ý:** PR đã duyệt mới tạo được PO; PO đã duyệt mới đủ điều kiện nhận hàng. Nút thao tác hiển thị theo quyền người dùng.

---

### Kế hoạch nhu cầu vật tư (Material Requirement Planning — MRP)

**Phạm vi áp dụng:** Báo cáo/màn hình tổng hợp nhu cầu vật tư dựa trên lệnh sản xuất, định mức (BOM) và tồn kho, giúp xác định cần mua bao nhiêu và khi nào.

Vào **Menu → Mua hàng → Kế hoạch nhu cầu vật tư**. Đặt điều kiện (kỳ, mặt hàng, kho) và **Xem** để hiển thị nhu cầu; có thể dùng kết quả làm cơ sở lập PR/PO.

> **Lưu ý:** Đây là màn tổng hợp để lập kế hoạch, không tạo/sửa chứng từ trực tiếp.
