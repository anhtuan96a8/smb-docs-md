# Phân quyền theo kho (Access Site)

**Nghiệp vụ áp dụng:** Giới hạn danh sách kho (site/warehouse) mà mỗi người dùng được phép truy cập và thao tác trong các phân hệ tồn kho và sản xuất. Dùng khi phân chia trách nhiệm theo kho hoặc chi nhánh.

> _Ảnh minh họa: chờ cung cấp._

Màn hình gồm ô chọn người dùng và bảng liệt kê các kho cùng cột cho phép truy cập.

Để phân quyền kho:

1. Vào **Menu → Công cụ thiết lập → Phân quyền kho**.
2. Nhấn **F3** tại ô người dùng và chọn **người dùng** cần cấp quyền. Hệ thống tải danh sách kho và trạng thái hiện tại.
3. Tích các **kho** được phép cho người dùng. Có thể dùng **Chọn tất cả** / **Bỏ chọn tất cả** để thao tác nhanh.
4. Nhấn **Lưu**.

### Giải thích các trường chính

- **Kho (Warehouse):** Danh sách toàn bộ kho trong hệ thống.
- **Cho phép (Rights):** Tích để người dùng được truy cập kho tương ứng.

### Các nút chức năng (web)

- **Chọn người dùng (F3):** Mở danh sách người dùng để chọn đối tượng cấp quyền.
- **Chọn tất cả / Bỏ chọn tất cả:** Bật/tắt quyền cho toàn bộ kho.
- **Lưu:** Ghi lại danh sách kho được phép cho người dùng. Cần quyền cập nhật.

> **Lưu ý:** Người dùng chỉ nhìn thấy và thao tác được trên các kho đã được cấp quyền; các kho không cấp sẽ bị ẩn khỏi danh mục chọn kho ở màn nghiệp vụ. Khi lưu, hệ thống xóa toàn bộ quyền kho cũ của người dùng rồi ghi lại theo danh sách hiện tại, nên cần gửi đủ trạng thái các kho. Chỉ người có quyền cập nhật mới thao tác được.
