# Loại đơn bán (Sale Order Type)

**Nghiệp vụ áp dụng:** Khai báo các loại đơn đặt bán để phân loại nghiệp vụ bán hàng. Mỗi loại đơn bán được chọn khi lập **đơn đặt bán**, giúp phân nhóm và thống kê đơn theo mục đích bán.

> _Ảnh minh họa: chờ cung cấp._

Để khai báo một loại đơn bán:

1. Vào **Menu → Dữ liệu gốc → Loại đơn bán**. Màn hình hiển thị danh sách các loại đơn bán đã khai báo.
2. Nhấn **Thêm mới** để mở cửa sổ nhập liệu.
3. Nhập **Mã loại** (chỉ dùng chữ cái A–Z và số 0–9, hệ thống tự chuyển thành chữ hoa) và **Tên** loại đơn bán.
4. Nhập thêm **Tên tiếng Anh**, **Tên tiếng Hàn**, **Ghi chú** nếu cần.
5. Bật **Đang áp dụng** để loại này khả dụng khi lập đơn; bật **Mặc định** nếu muốn dùng làm loại chọn sẵn.
6. Nhấn **Lưu**.

### Giải thích các trường chính

- **Mã loại:** Mã định danh của loại đơn bán, bắt buộc, chỉ gồm chữ và số, viết hoa. Đây là khóa nhận diện nên không nên sửa sau khi đã phát sinh đơn.
- **Tên:** Tên tiếng Việt của loại đơn bán, bắt buộc.
- **Tên tiếng Anh / Tên tiếng Hàn:** Tên hiển thị theo ngôn ngữ, tùy chọn.
- **Đang áp dụng:** Chỉ những loại đang áp dụng mới hiển thị để chọn ở các màn hình lập đơn. Tùy chọn.
- **Mặc định:** Loại được chọn sẵn khi lập đơn mới. Chỉ một loại được đặt mặc định; khi bật một dòng thì các dòng khác tự bỏ mặc định. Tùy chọn.
- **Ghi chú:** Diễn giải thêm, tùy chọn.

### Các nút chức năng

- **Thêm mới:** Tạo một loại đơn bán mới.
- **Sửa:** Mở dòng đang chọn để chỉnh sửa thông tin.
- **Sao chép:** Tạo dòng mới dựa trên một dòng có sẵn (phải nhập mã mới).
- **Xóa:** Xóa dòng đang chọn.
- **Xóa nhiều:** Xóa các dòng đã tick chọn.
- **Lưu:** Ghi lại thông tin trong cửa sổ nhập liệu.
- **Xuất Excel:** Kết xuất danh sách hiện có ra tệp Excel.

### Lưu ý

> Không thể xóa hoặc đổi mã một loại đơn bán khi đã có đơn đặt bán sử dụng loại đó; hệ thống sẽ chặn thao tác.

> Tại đơn vị, loại đơn bán tương ứng với các **loại nghiệp vụ xuất kho (mã bắt đầu bằng S)** — gồm 4 nhóm: **S1** (xuất NVL cho sản xuất), **S2** (xuất bán), **S3** (xuất khác), **S4** (hàng bán trả lại). Danh sách chi tiết từng mã (S101, S201–S205, S301–S306, S401–S402) xem tại **Dữ liệu gốc → Loại xuất/nhập kho**.
