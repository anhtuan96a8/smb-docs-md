# Phân hệ Bán hàng (Sales Order)

Phân hệ Bán hàng quản lý toàn bộ quy trình bán hàng từ báo giá đến giao hàng và trả lại (nếu có), đồng thời liên kết dữ liệu sang phân hệ Kế toán phải thu (AR). Đây là điểm bắt đầu của dòng dữ liệu doanh thu trong hệ thống ERP.

### Quy trình nghiệp vụ tổng thể

Một chu trình bán hàng đầy đủ đi qua các bước:

1. **Bảng giá bán** — thiết lập đơn giá bán theo khách hàng, mặt hàng, thời hạn hiệu lực.
2. **Báo giá (SQ)** — gửi báo giá cho khách; sau khi duyệt có thể sinh bảng giá và chuyển thành đơn đặt bán.
3. **Đơn đặt bán (SO)** — ghi nhận đơn hàng của khách: mặt hàng, số lượng, đơn giá, ngày giao, địa chỉ giao.
4. **Xuất kho bán hàng / Phiếu giao hàng (S2)** — tạo từ đơn đặt bán, ghi giảm tồn kho và làm căn cứ xuất hóa đơn.
5. **Hàng bán trả lại** — xử lý hàng khách trả (nếu có).
6. **Cập nhật hóa đơn đầu ra** — đối chiếu và gắn hóa đơn VAT đầu ra với chứng từ bán hàng, chuyển sang AR.

### Cấu trúc tài liệu phân hệ

Tài liệu phân hệ được chia theo phân mục chức năng, tương ứng menu của phần mềm:

- **Phân mục nhập liệu** — tạo và chỉnh sửa các chứng từ bán hàng: bảng giá, báo giá, đơn đặt bán, phiếu giao hàng, hàng bán trả lại, cập nhật hóa đơn đầu ra.
- **Phân mục xử lý** — trình duyệt, phê duyệt và các bước xử lý trạng thái chứng từ (Submit / Approve, kế hoạch giao hàng ngày SOP).
- **Phân mục báo cáo** — báo cáo tình hình bán hàng, giao hàng, tồn đọng đơn, đơn giá, xuất nhập khẩu.

### Trạng thái chứng từ

Chứng từ bán hàng vận hành theo các trạng thái:

- **Open (Mở)**: chứng từ vừa tạo, được phép sửa/xóa/sao chép.
- **Processing (Đang xử lý)**: đã đưa vào quy trình (đã có phát sinh giao hàng), chỉ sửa được một số trường giới hạn.
- **Completed (Hoàn thành)**: đã kết thúc quy trình, không sửa được; có thể mở lại (ReOpen) về Processing nếu đủ quyền.
- **Cancelled (Hủy)**: chứng từ đã hủy, không sửa được.

### Phím tắt dùng chung

- **F3**: mở danh sách chọn (khách hàng, mặt hàng, thuế, thời hạn thanh toán, kho...) tại ô đang đứng.
- Các nút thao tác chuẩn trên thanh công cụ: **Thêm mới**, **Lưu**, **Sao chép**, **Xóa**, **In**, **Đóng**.
