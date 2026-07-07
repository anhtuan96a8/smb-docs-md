# Phân hệ Mua hàng (Purchase Order)

Phân hệ Mua hàng quản lý toàn bộ quy trình mua hàng từ yêu cầu, đặt mua đến nhập kho và trả lại nhà cung cấp (nếu có), đồng thời liên kết dữ liệu sang phân hệ Kế toán phải trả (AP). Đây là điểm bắt đầu của dòng dữ liệu chi phí mua hàng và công nợ nhà cung cấp trong ERP.

### Quy trình nghiệp vụ tổng thể

1. **Bảng giá nhà cung cấp** — thiết lập đơn giá mua theo nhà cung cấp và mặt hàng.
2. **Yêu cầu mua hàng (PR)** — bộ phận có nhu cầu lập phiếu yêu cầu; sau khi duyệt sẽ là căn cứ tạo đơn đặt mua.
3. **Đơn đặt mua (PO)** — đặt hàng nhà cung cấp: mặt hàng, số lượng, đơn giá, thời hạn giao. PO có thể tạo mới hoặc tạo từ PR đã duyệt.
4. **Phiếu nhập kho mua hàng (Order Receipt)** — nhận hàng vào kho theo PO, ghi tăng tồn kho.
5. **Trả lại hàng mua** — xử lý hàng trả nhà cung cấp (nếu có).
6. **Cập nhật hóa đơn đầu vào** — đối chiếu và gắn hóa đơn VAT đầu vào với chứng từ nhập, chuyển sang AP.

### Cấu trúc tài liệu phân hệ

- **Phân mục nhập liệu** — bảng giá nhà cung cấp, yêu cầu mua hàng, đơn đặt mua, cập nhật đơn giá PO, phiếu nhập kho, trả lại hàng mua, cập nhật hóa đơn đầu vào.
- **Phân mục xử lý** — trình/duyệt PR và PO, kế hoạch nhu cầu vật tư (MRP).
- **Phân mục báo cáo** — tình trạng PR/PO, đơn tồn đọng, hàng nhận chưa có hóa đơn, tình hình mua hàng theo tháng, báo cáo gia công.

### Trạng thái chứng từ

Giống các chứng từ khác trong ERP: **Open** (mở, sửa được), **Processing** (đang xử lý, sửa giới hạn), **Completed** (hoàn thành), **Cancelled** (hủy). Mặc định chứng từ mới ở trạng thái Open, loại tiền VND với tỷ giá 1.

### Phím tắt dùng chung

- **F3**: mở danh sách chọn (nhà cung cấp, mặt hàng, thuế, thời hạn thanh toán, kho...).
- Nút thao tác chuẩn: **Thêm mới**, **Lưu**, **Sao chép**, **Xóa**, **In**, **Đóng**.
