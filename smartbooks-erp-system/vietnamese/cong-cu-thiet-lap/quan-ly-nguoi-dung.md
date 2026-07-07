# Quản lý người dùng (User Manager)

**Nghiệp vụ áp dụng:** Tạo mới, cập nhật tài khoản đăng nhập của người dùng, gán nhóm quyền và bật/tắt trạng thái hoạt động. Đây là màn của quản trị viên, khác với màn Đổi mật khẩu (dành cho chính người đang đăng nhập).

> _Ảnh minh họa: chờ cung cấp._

Màn hình gồm danh sách người dùng và khu vực nhập thông tin tài khoản.

Để tạo hoặc sửa người dùng:

1. Vào **Menu → Công cụ thiết lập → Quản lý người dùng**.
2. Nhấn **Thêm mới** để tạo tài khoản; hoặc **nhấp đúp** vào một dòng trong danh sách để sửa.
3. Nhập **Tên đăng nhập (User ID)**, **Họ tên (User Name)**, **Mật khẩu** và **Nhập lại mật khẩu**, chọn **Nhóm quyền (Group ID)**, nhập **Phòng ban / Điện thoại / Email** nếu có.
4. Đặt **Trạng thái hoạt động** (kích hoạt hoặc ngừng hoạt động).
5. Nhấn **Lưu**.

### Giải thích các trường chính

- **Tên đăng nhập:** Mã tài khoản đăng nhập, được chuẩn hóa viết hoa; bắt buộc.
- **Họ tên:** Tên hiển thị của người dùng; bắt buộc.
- **Mật khẩu / Nhập lại mật khẩu:** Hai ô phải khớp nhau; mật khẩu được mã hóa trước khi lưu.
- **Nhóm quyền:** Nhóm phân quyền gán cho người dùng (mặc định là nhóm chung khi tạo mới).
- **Trạng thái hoạt động:** Kích hoạt cho phép đăng nhập; ngừng hoạt động chặn đăng nhập nhưng vẫn giữ tài khoản.

### Các nút chức năng (web)

- **Thêm mới:** Tạo tài khoản mới với giá trị mặc định. Cần quyền tạo.
- **Lưu:** Ghi tài khoản (thêm mới hoặc cập nhật). Cần quyền cập nhật.

> **Lưu ý:** Mật khẩu được mã hóa ở phía trình duyệt trước khi gửi lên máy chủ. Nên **ngừng hoạt động** tài khoản không còn dùng thay vì xóa, để giữ lịch sử thao tác. Việc gán nhóm quyền quyết định phạm vi truy cập của người dùng; hãy kết hợp với các màn phân quyền module/biểu mẫu/kho để kiểm soát chi tiết.
