# Trung tâm làm việc (Work Center)

**Nghiệp vụ áp dụng:** Khai báo danh mục trung tâm/khu vực thực hiện công đoạn sản xuất. Trung tâm làm việc được dùng lại khi cấu hình công đoạn và job center trong mô hình sản xuất, và là cơ sở để tính năng lực, thời gian và chi phí cho từng khu vực làm việc.

> _Ảnh minh họa: chờ cung cấp._

Để khai báo trung tâm làm việc:

1. Vào **Menu → Dữ liệu gốc → Trung tâm làm việc**.
2. Nhấn **Thêm mới**, nhập **Mã** và **Tên** trung tâm.
3. Khai báo các thông số năng lực và chi phí (hiệu suất, công suất, thời gian làm việc, chi phí...) nếu đơn vị theo dõi.
4. Bật trạng thái **Hoạt động** và nhấn **Lưu**.

### Giải thích các trường chính

- **Mã:** mã trung tâm làm việc, là khóa nhận diện, bắt buộc và không trùng. Hệ thống tự chuyển thành chữ in hoa khi lưu.
- **Tên (tiếng Việt):** tên trung tâm, bắt buộc. Có thể nhập thêm tên tiếng Anh và tiếng Hàn (tùy chọn).
- **Hiệu suất thời gian và Công suất:** thông số năng lực, không được nhỏ hơn 0. Mặc định 100.
- **Thời gian làm việc:** số giờ làm việc quy chuẩn, không được nhỏ hơn 0. Mặc định 40.
- **Thời gian chuẩn bị / vệ sinh:** thời gian setup và làm sạch trước/sau công đoạn (tùy chọn).
- **Chi phí theo thời gian / theo nhân công:** đơn giá chi phí, không được nhỏ hơn 0.
- **Mục tiêu OEE:** chỉ tiêu hiệu quả thiết bị (tùy chọn).
- **Tài khoản chi phí:** tài khoản kế toán gắn với trung tâm (tùy chọn).
- **Ghi chú:** diễn giải thêm (tùy chọn).
- **Hoạt động:** chỉ trung tâm đang hoạt động mới nên dùng khi cấu hình công đoạn.

### Các nút chức năng

- **Thêm mới:** tạo trung tâm làm việc mới.
- **Sửa:** mở một dòng để chỉnh sửa thông tin.
- **Sao chép:** tạo bản mới dựa trên một trung tâm sẵn có (cần nhập mã mới).
- **Xóa / Xóa nhiều:** xóa một hoặc nhiều dòng đã chọn.
- **Lưu:** ghi lại thông tin.
- **Export:** kết xuất danh sách trung tâm ra Excel.

### Lưu ý

> Nên khai báo trung tâm làm việc **trước khi** cấu hình công đoạn và job center, vì các màn đó tham chiếu mã trung tâm ở đây.

> Không nên xóa trung tâm đang được công đoạn hoặc job center sử dụng để tránh mất liên kết dữ liệu sản xuất.
