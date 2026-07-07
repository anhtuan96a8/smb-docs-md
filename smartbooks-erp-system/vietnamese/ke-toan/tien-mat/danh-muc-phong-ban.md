# Danh mục phòng ban (Department List)

**Nghiệp vụ áp dụng:** Khai báo danh mục phòng ban/bộ phận để gán cho nhân viên và theo dõi chi phí, thu chi theo bộ phận. Đây là danh mục nền dùng chung cho nhiều phân hệ.

<figure><img src="../../.gitbook/assets/ca-danh-muc-phong-ban.png" alt=""><figcaption></figcaption></figure>

Để khai báo phòng ban:

1. Vào **Menu → Kế toán → Tiền mặt → Danh mục phòng ban**.
2. Nhấn **Thêm mới** để mở form trắng.
3. Nhập **Mã phòng ban** (hệ thống tự viết hoa mã), **Tên tiếng Việt** và **Tên tiếng Anh**.
4. Nhấn **Lưu**.

Để sửa: chọn dòng trên lưới, thông tin đổ lên form (mã phòng ban bị khóa), chỉnh tên rồi **Lưu**. Để xóa: chọn dòng và nhấn **Xóa**.

### Giải thích trường chính

- **Mã phòng ban:** Khóa chính, bắt buộc, không trùng. Hệ thống tự viết hoa khi rời ô.
- **Tên tiếng Việt / Tên tiếng Anh:** Mô tả tên phòng ban theo hai ngôn ngữ.

### Các nút chức năng

- **Thêm mới:** Mở form trắng để nhập phòng ban mới (yêu cầu quyền tạo).
- **Lưu:** Ghi mới hoặc cập nhật phòng ban (yêu cầu quyền cập nhật).
- **Xóa:** Xóa phòng ban đang chọn (yêu cầu quyền xóa).
- **Xuất Excel:** Kết xuất danh sách phòng ban đang hiển thị ra tệp Excel.

> **Lưu ý:** Không thể xóa phòng ban đang được sử dụng (đã gán cho nhân viên hoặc phát sinh trên chứng từ) — hệ thống sẽ báo không xóa được. Cần bỏ liên kết ở các nơi đang dùng trước khi xóa.

> **Liên kết phân hệ:** Mã phòng ban được chọn tại ô **Phòng ban** khi khai báo nhân viên trong Danh mục nhân viên, và dùng làm chiều theo dõi chi phí/thu chi theo bộ phận.
