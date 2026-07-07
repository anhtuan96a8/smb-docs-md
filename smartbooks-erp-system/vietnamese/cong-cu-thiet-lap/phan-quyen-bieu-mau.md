# Phân quyền theo biểu mẫu (Access Rights Form)

**Nghiệp vụ áp dụng:** Cấp quyền chi tiết đến từng màn hình/biểu mẫu và báo cáo cho từng người dùng, gồm các quyền hiển thị, thêm, xem, sửa, xóa, in, xuất, tải lên, tải xuống. Đây là lớp phân quyền chi tiết nhất trong hệ thống.

> _Ảnh minh họa: chờ cung cấp._

Màn hình gồm ô chọn người dùng và một bảng liệt kê các biểu mẫu/báo cáo cùng các cột quyền.

Để phân quyền biểu mẫu:

1. Vào **Menu → Công cụ thiết lập → Phân quyền biểu mẫu**.
2. Nhấn **F3** (hoặc biểu tượng tìm) tại ô người dùng để chọn **người dùng** cần cấp quyền. Hệ thống tải danh sách biểu mẫu và trạng thái quyền hiện tại của người đó.
3. Tích/bỏ tích các quyền cho từng biểu mẫu. Có thể tích cả cột (tiêu đề cột) để áp một loại quyền cho mọi biểu mẫu đang hiển thị.
4. Nhấn **Lưu**.

### Giải thích các cột quyền

- **Hiển thị (Show):** Cho phép biểu mẫu xuất hiện trong menu của người dùng.
- **Thêm / Xem / Sửa / Xóa:** Quyền thao tác cơ bản trên chứng từ của biểu mẫu.
- **In / Xuất:** Quyền in và xuất dữ liệu (ví dụ ra Excel).
- **Tải lên / Tải xuống:** Quyền đính kèm và tải tập tin nếu biểu mẫu hỗ trợ.

### Các nút chức năng (web)

- **Chọn người dùng (F3):** Mở danh sách người dùng để chọn đối tượng cấp quyền.
- **Tích toàn cột:** Bật/tắt một loại quyền cho tất cả biểu mẫu đang hiển thị.
- **Lưu:** Ghi toàn bộ quyền của người dùng. Cần quyền cập nhật.

> **Lưu ý:** Nên cấp quyền tối thiểu — chỉ mở biểu mẫu và thao tác mà người dùng thực sự cần theo chức danh. Các nút Thêm/Sửa/Xóa/In/Xuất trên màn nghiệp vụ hiển thị đúng theo quyền cấp ở đây. Khi lưu, hệ thống xóa toàn bộ quyền cũ của người dùng rồi ghi lại theo bảng hiện tại, nên cần gửi đủ trạng thái các dòng. Việc lưu quyền biểu mẫu đồng thời cập nhật lại **quyền truy cập phân hệ (module)** theo các biểu mẫu được bật hiển thị.
