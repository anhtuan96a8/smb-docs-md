# Kế toán tổng hợp (General Ledger — GL)

Kế toán tổng hợp là trung tâm của phân hệ Kế toán, nơi tập hợp toàn bộ bút toán từ các phân hệ (mua, bán, kho, tiền mặt, tài sản...) và các bút toán nhập tay, làm cơ sở lên sổ sách và báo cáo tài chính. Đây là điểm hợp nhất dòng dữ liệu kế toán của toàn hệ thống.

### Cấu trúc sub-module

Mỗi màn hình là một trang riêng, nhóm theo chức năng:

- **Danh mục (Master Data):** Danh mục tài khoản, Lớp tài khoản, Thiết lập bảng cân đối, Khai báo bút toán kết chuyển.
- **Nhập liệu (Input):** Nhập bút toán tổng hợp, Danh sách bút toán.
- **Xử lý (Process):** Bỏ ghi sổ, Khóa kỳ theo tháng.
- **Truy vấn (Inquiry):** Chi tiết hạch toán.
- **Báo cáo (Report):** Bảng cân đối phát sinh, Bảng cân đối kế toán, Kết quả kinh doanh, Lưu chuyển tiền tệ, Sổ cái, Giá thành, Giá vốn... (xem trang Báo cáo).

### Trạng thái chứng từ

- **Chưa ghi sổ (Hold):** chứng từ mới lưu, sửa/xóa được.
- **Đã ghi sổ (Released/Posted):** đã lên sổ, không sửa trực tiếp — phải bỏ ghi sổ (Un-release) trước khi điều chỉnh.

### Nguyên tắc chung

- Mọi bút toán phải **cân**: tổng Nợ = tổng Có (cả nguyên tệ và quy đổi).
- Ngày chứng từ phải thuộc **kỳ kế toán đang mở**; kỳ đã khóa không nhập/sửa được.
- Định khoản theo hệ thống tài khoản đã khai báo (theo TT200/TT133 tùy chính sách doanh nghiệp).

### Phím tắt dùng chung

- **F3:** mở danh sách chọn (tài khoản, khách hàng/nhà cung cấp, mã phân bổ...).
- Nút thao tác chuẩn: **Thêm mới**, **Lưu**, **Sao chép**, **Xóa**, **In**, **Đóng**.
