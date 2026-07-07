# Kế toán phải trả (Account Payables — AP)

Kế toán phải trả quản lý công nợ với nhà cung cấp: ghi nhận hóa đơn mua (phải trả), theo dõi số dư tài khoản 331 và các báo cáo công nợ, tuổi nợ, thuế GTGT đầu vào. Dữ liệu AP liên kết với phân hệ Mua hàng (cập nhật hóa đơn đầu vào chuyển sang AP) và với Tiền mặt/Ngân hàng khi thanh toán.

### Cấu trúc sub-module

- **Nhập liệu:** Nhập chứng từ phải trả (hóa đơn nhà cung cấp).
- **Báo cáo:** Chi tiết công nợ nhà cung cấp, Sổ tài khoản 331–338, Bảng kê thuế đầu vào, Tuổi nợ, Nợ quá hạn, Chứng từ theo nhà cung cấp... (xem trang Báo cáo).

### Liên kết phân hệ

- Hóa đơn mua từ **phân hệ Mua hàng** (Cập nhật hóa đơn đầu vào) chuyển sang AP để theo dõi công nợ.
- Việc **thanh toán** nhà cung cấp được ghi nhận ở phân hệ Tiền mặt/Ngân hàng (Cash Management), giảm trừ số dư 331.

### Trạng thái chứng từ

Giống kế toán tổng hợp: **Chưa ghi sổ** (sửa/xóa được) và **Đã ghi sổ** (phải bỏ ghi sổ trước khi sửa). Ngày chứng từ phải thuộc kỳ đang mở.

> **Lưu ý:** Nội dung sub-module này tham chiếu bản hướng dẫn SmartBooks (Windows) vì cùng nghiệp vụ kế toán phải trả; giao diện web có thể khác đôi chút về bố cục nút.
