# Danh mục kho (Site)

**Nghiệp vụ áp dụng:** Khai báo các kho (site) trong hệ thống. Mỗi kho là một đơn vị lưu trữ được dùng trong mọi chứng từ nhập, xuất, chuyển và tồn kho. Kho cũng có thể gắn với một nhà máy để phân biệt nơi lưu hàng.

> _Ảnh minh họa: chờ cung cấp._

### Thêm mới, sửa, xóa

1. Vào **Menu → Dữ liệu gốc → Danh mục kho**.
2. Nhấn **Thêm mới**, nhập **Mã kho** và **Tên kho** (tiếng Việt / tiếng Anh).
3. Chọn **Nhà máy** và **Loại kho**, tích các cờ quản lý cần dùng.
4. Nhấn **Lưu** để ghi lại.
5. Để **sửa**: chọn một dòng trên lưới, thông tin được đưa lên form (mã kho khóa lại, không sửa được), chỉnh sửa rồi **Lưu**.
6. Để **xóa**: chọn kho cần xóa và nhấn **Xóa**.

### Các trường chính

- **Mã kho:** khóa nhận diện kho, bắt buộc, tự động viết hoa. Không sửa được sau khi đã lưu.
- **Tên kho (VN/EN):** tên hiển thị của kho.
- **Nhà máy:** chọn nhà máy mà kho trực thuộc; hệ thống kiểm tra nhà máy phải tồn tại và đang hoạt động.
- **Loại kho:** phân loại kho theo danh mục có sẵn, bắt buộc chọn.
- **Quản lý vị trí:** bật nếu kho được chia thành các vị trí lưu chi tiết (kệ, ô, khu vực).
- **Kiểm soát tồn âm:** bật để hệ thống chặn nghiệp vụ làm tồn kho bị âm.
- **Cờ kiểm tra chất lượng (IQC / PQC / OQC):** đánh dấu kho có tham gia các bước kiểm tra chất lượng nhập / trong quá trình / xuất.

### Các nút chức năng

- **Thêm mới:** làm mới form để khai báo kho mới.
- **Lưu:** ghi kho mới hoặc cập nhật kho đang sửa.
- **Xóa:** xóa kho đang chọn.
- **Xuất Excel:** xuất danh sách kho ra tệp Excel.

> **Lưu ý:** Không xóa được kho đã phát sinh chứng từ (nhập, xuất, tồn kho). Nếu đã bật quản lý vị trí, cần khai báo thêm ở màn Vị trí lưu kho.
