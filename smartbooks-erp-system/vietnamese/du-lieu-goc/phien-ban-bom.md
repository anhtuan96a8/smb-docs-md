# Phiên bản BOM (BOM Version)

**Nghiệp vụ áp dụng:** Quản lý các phiên bản định mức nguyên vật liệu (BOM). Phiên bản BOM được chọn khi khai báo định mức, khi lập lệnh sản xuất và trong danh sách BOM, giúp phân biệt các bộ định mức khác nhau của cùng một sản phẩm.

> _Ảnh minh họa: chờ cung cấp._

Để khai báo phiên bản BOM:

1. Vào **Menu → Dữ liệu gốc → Phiên bản BOM**.
2. Nhấn **Thêm mới**, nhập **Mã phiên bản** và **Tên phiên bản**.
3. Nhập thêm tên tiếng Anh, tiếng Hàn, **Ghi chú** nếu cần và đánh dấu **Hiệu lực**.
4. Nhấn **Lưu**.

### Giải thích các trường chính

- **Mã phiên bản:** khóa nhận diện phiên bản, không trùng. Hệ thống tự chuẩn hóa thành chữ in hoa và loại bỏ khoảng trắng thừa khi lưu (bắt buộc).
- **Tên phiên bản:** tên hiển thị của phiên bản; có thể nhập thêm tên tiếng Anh và tiếng Hàn (tên chính bắt buộc).
- **Ghi chú:** mô tả thêm về phiên bản (tùy chọn).
- **Hiệu lực:** chỉ phiên bản còn hiệu lực mới xuất hiện trong danh sách chọn ở BOM, lệnh sản xuất và danh sách BOM (tùy chọn).

### Các nút chức năng

- **Thêm mới:** mở màn nhập một phiên bản mới.
- **Sao chép:** tạo phiên bản mới dựa trên phiên bản có sẵn (mã để trống để nhập lại).
- **Sửa:** mở phiên bản đang chọn để chỉnh sửa; không đổi được mã.
- **Xóa / Xóa nhiều dòng:** xóa phiên bản đang chọn hoặc các dòng đã tick.
- **Lưu:** ghi lại phiên bản BOM.
- **Xuất Excel:** kết xuất danh sách phiên bản ra Excel; nếu có chọn dòng thì chỉ xuất các dòng đã chọn.

### Lưu ý

> Không xóa được phiên bản đã được dùng trong định mức (BOM). Trường hợp này hệ thống chặn xóa và báo lỗi; nên đánh dấu ngừng hiệu lực thay vì xóa.

> Phiên bản BOM là danh mục dùng chéo nhiều màn (BOM, danh sách BOM, lệnh sản xuất); đổi mã phiên bản đã sử dụng có thể ảnh hưởng đến các dữ liệu đang tham chiếu.
