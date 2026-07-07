# Thiết lập quyền (Permission Setting)

**Nghiệp vụ áp dụng:** Màn tổng hợp gom ba nhóm cấu hình quyền và tuyến duyệt vào cùng một chỗ, giúp quản trị viên thiết lập nhanh cho từng người dùng: quyền biểu mẫu/báo cáo, quyền kho, và tuyến duyệt phê duyệt.

> _Ảnh minh họa: chờ cung cấp._

Màn hình chia thành ba thẻ (tab).

### Thẻ Quyền biểu mẫu

1. Nhấn **F3** để chọn **người dùng**. Hệ thống tải danh sách biểu mẫu/báo cáo cùng quyền hiện tại, nhóm theo phân hệ.
2. Tích/bỏ tích quyền cho từng biểu mẫu; có thể tích toàn cột hoặc toàn nhóm phân hệ.
3. Nhấn **Lưu**. Khi lưu, hệ thống đồng thời đồng bộ lại quyền truy cập phân hệ (module) của người dùng theo các biểu mẫu được bật.

### Thẻ Quyền kho

1. Nhấn **F3** để chọn **người dùng**. Hệ thống tải danh sách kho và trạng thái được phép.
2. Tích các kho được phép; có thể tích toàn cột.
3. Nhấn **Lưu**.

### Thẻ Duyệt (Approval)

1. Chuyển sang thẻ này để tải danh sách tuyến duyệt.
2. Nhấn **Thêm mới**, chọn **Loại chứng từ cần duyệt (Approval Item)**; hệ thống gợi ý **cấp duyệt (Level)** kế tiếp.
3. Chọn một hoặc nhiều **người duyệt (Approver)** cho cấp đó, đặt **trạng thái áp dụng**.
4. Nhấn **Lưu**. Có thể **Sửa** hoặc **Xóa** một tuyến duyệt.

### Các nút chức năng (web)

- **Chọn người dùng (F3):** Chọn đối tượng cấu hình quyền.
- **Tích toàn cột / toàn nhóm:** Áp nhanh một loại quyền.
- **Thêm mới / Sửa / Xóa (thẻ Duyệt):** Quản lý tuyến duyệt theo cấp.
- **Lưu:** Ghi lại cấu hình của thẻ đang mở. Cần quyền tương ứng.

> **Lưu ý:** Việc lưu quyền biểu mẫu và quyền kho được thực hiện theo kiểu xóa hết quyền cũ của người dùng rồi ghi lại toàn bộ theo bảng hiện tại, nên cần giữ đủ trạng thái các dòng. Với tuyến duyệt, các cấp phải liên tục theo từng loại chứng từ; hệ thống chỉ cho xóa cấp duyệt cao nhất của một loại chứng từ. Chỉ người có quyền tạo/cập nhật/xóa mới thao tác được.
