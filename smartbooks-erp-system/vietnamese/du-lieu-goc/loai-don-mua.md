# Loại đơn mua (Purchase Order Type)

**Nghiệp vụ áp dụng:** Khai báo các loại đơn đặt mua để phân loại nghiệp vụ mua hàng (ví dụ mua thường, mua nhập khẩu, thuê gia công). Mỗi loại đơn mua được chọn khi lập **đơn đặt mua**, giúp phân nhóm và thống kê đơn theo mục đích mua.

> _Ảnh minh họa: chờ cung cấp._

Để khai báo một loại đơn mua:

1. Vào **Menu → Dữ liệu gốc → Loại đơn mua**. Màn hình hiển thị danh sách các loại đơn mua đã khai báo.
2. Nhấn **Thêm mới** để mở cửa sổ nhập liệu.
3. Nhập **Mã loại** (chỉ dùng chữ cái A–Z và số 0–9, hệ thống tự chuyển thành chữ hoa) và **Tên** loại đơn mua.
4. Nhập thêm **Tên tiếng Anh**, **Tên tiếng Hàn**, **Ghi chú** nếu cần.
5. Bật **Đang áp dụng** để loại này khả dụng khi lập đơn; bật **Mặc định** nếu muốn dùng làm loại chọn sẵn.
6. Nhấn **Lưu**.

### Giải thích các trường chính

- **Mã loại:** Mã định danh của loại đơn mua, bắt buộc, chỉ gồm chữ và số, viết hoa. Đây là khóa nhận diện nên không nên sửa sau khi đã phát sinh đơn.
- **Tên:** Tên tiếng Việt của loại đơn mua, bắt buộc.
- **Tên tiếng Anh / Tên tiếng Hàn:** Tên hiển thị theo ngôn ngữ, tùy chọn.
- **Đang áp dụng:** Chỉ những loại đang áp dụng mới hiển thị để chọn ở các màn hình lập đơn. Tùy chọn.
- **Mặc định:** Loại được chọn sẵn khi lập đơn mới. Chỉ một loại được đặt mặc định; khi bật một dòng thì các dòng khác tự bỏ mặc định. Tùy chọn.
- **Ghi chú:** Diễn giải thêm, tùy chọn.

### Các nút chức năng

- **Thêm mới:** Tạo một loại đơn mua mới.
- **Xem:** Mở xem chi tiết dòng đang chọn.
- **Sửa:** Mở dòng đang chọn để chỉnh sửa thông tin.
- **Sao chép:** Tạo dòng mới dựa trên một dòng có sẵn (phải nhập mã mới).
- **Xóa:** Xóa dòng đang chọn.
- **Xóa nhiều:** Xóa các dòng đã tick chọn.
- **Lưu:** Ghi lại thông tin trong cửa sổ nhập liệu.
- **Xuất Excel:** Kết xuất danh sách hiện có ra tệp Excel.

### Lưu ý

> Không thể xóa hoặc đổi mã một loại đơn mua khi đã có đơn đặt mua sử dụng loại đó; hệ thống sẽ chặn thao tác.

> Tại đơn vị, loại đơn mua tương ứng với các **loại nghiệp vụ nhập kho (mã bắt đầu bằng R)** — gồm 4 nhóm: **R1** (nhập mua), **R2** (nhập từ sản xuất), **R3** (nhập khác), **R4** (trả lại nhà cung cấp). Danh sách chi tiết từng mã (R101–R113, R201, R301–R305, R401–R402) xem tại **Dữ liệu gốc → Loại xuất/nhập kho**.
