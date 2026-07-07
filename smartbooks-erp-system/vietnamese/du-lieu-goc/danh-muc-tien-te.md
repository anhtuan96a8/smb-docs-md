# Danh mục tiền tệ (Currency List)

**Nghiệp vụ áp dụng:** Khai báo các loại tiền sử dụng trong giao dịch cùng tỷ giá và ngày hiệu lực. Chọn một loại tiền làm tiền tệ chính (thường là VND, tỷ giá 1); các ngoại tệ khác nhập tỷ giá và được sử dụng khi lập chứng từ.

> _Ảnh minh họa: chờ cung cấp._

### Thêm mới

1. Vào **Menu → Dữ liệu gốc → Danh mục tiền tệ**.
2. Nhấn **Thêm mới** (hoặc Ctrl+N).
3. Nhập **Mã tiền tệ** (tối đa 3 ký tự, ví dụ VND, USD), **Tên tiếng Việt/Tiếng Anh**, **Tỷ giá** và **Ngày hiệu lực**.
4. Nhấn **Lưu** (hoặc Ctrl+S).

### Sửa

1. Chọn dòng cần sửa để nạp thông tin lên biểu mẫu (mã tiền tệ khóa lại, không đổi được).
2. Chỉnh sửa tỷ giá, mô tả hoặc ngày hiệu lực, nhấn **Lưu**.

### Xóa

1. Chọn dòng cần xóa, nhấn **Xóa** (hoặc Ctrl+D) và xác nhận. Không xóa được loại tiền đang được dùng trong khách hàng hoặc chứng từ mua/bán.

### Các trường chính

- **Mã tiền tệ:** mã loại tiền, tối đa 3 ký tự (bắt buộc).
- **Tên tiếng Việt / Tên tiếng Anh:** mô tả loại tiền; phải nhập ít nhất một trong hai (bắt buộc).
- **Tỷ giá:** tỷ giá quy đổi so với tiền tệ chính (bắt buộc, không được âm). Tiền tệ chính có tỷ giá 1.
- **Ngày hiệu lực:** ngày bắt đầu áp dụng tỷ giá (bắt buộc).
- **Tiền tệ chính:** đánh dấu loại tiền chính của hệ thống. Chỉ một loại tiền được đặt làm chính; nếu đã có loại khác là tiền chính, hệ thống sẽ báo lỗi.

### Các nút chức năng

- **Thêm mới / Lưu / Xóa:** thêm, lưu và xóa loại tiền.
- **Xuất Excel:** xuất danh sách tiền tệ đang hiển thị ra tệp Excel.

> **Lưu ý:** Với giao dịch bằng ngoại tệ, tỷ giá thực tế được nhập lại tại từng chứng từ theo ngày phát sinh; tỷ giá trong danh mục dùng làm giá trị tham chiếu mặc định.
