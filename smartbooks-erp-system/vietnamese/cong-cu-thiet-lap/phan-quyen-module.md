# Phân quyền theo module (Access Rights Module)

**Nghiệp vụ áp dụng:** Cấp quyền cho từng người dùng được truy cập những phân hệ (module) nào của ERP. Menu chỉ hiển thị phân hệ khi người dùng có quyền tương ứng.

> _Ảnh minh họa: chờ cung cấp._

Màn hình gồm ô chọn người dùng và bảng liệt kê các phân hệ cùng cột cho phép truy cập.

Để phân quyền module:

1. Vào **Menu → Công cụ thiết lập → Phân quyền module**.
2. Nhấn **F3** tại ô người dùng và chọn **người dùng** cần cấp quyền. Hệ thống tải danh sách phân hệ và trạng thái hiện tại.
3. Tích các **phân hệ** được phép cho người dùng. Có thể dùng **Chọn tất cả** / **Bỏ chọn tất cả**.
4. Nhấn **Lưu**.

### Giải thích các trường chính

- **Phân hệ (Module):** Danh sách các phân hệ của hệ thống (ví dụ Kế toán, Kho, Mua hàng, Bán hàng...).
- **Cho phép (Rights):** Tích để người dùng được truy cập phân hệ tương ứng.

### Các nút chức năng (web)

- **Chọn người dùng (F3):** Mở danh sách người dùng để chọn đối tượng cấp quyền.
- **Chọn tất cả / Bỏ chọn tất cả:** Bật/tắt quyền cho toàn bộ phân hệ.
- **Lưu:** Ghi lại danh sách phân hệ được phép. Cần quyền cập nhật.

> **Lưu ý:** Đây là lớp phân quyền cấp cao nhất — tắt một phân hệ sẽ ẩn toàn bộ phân hệ đó khỏi menu người dùng dù đã cấp quyền biểu mẫu bên trong. Nên kết hợp với **Phân quyền biểu mẫu** để kiểm soát chi tiết các màn hình trong từng phân hệ. Khi lưu quyền biểu mẫu, hệ thống cũng tự đồng bộ lại quyền module theo các biểu mẫu được bật hiển thị. Khi lưu, hệ thống xóa quyền module cũ của người dùng rồi ghi lại theo bảng hiện tại. Chỉ người có quyền cập nhật mới thao tác được.
