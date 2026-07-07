# Thiết lập báo cáo (Setup Reports)

**Nghiệp vụ áp dụng:** Khai báo và cấu hình danh mục báo cáo động dùng chung. Mỗi báo cáo được gắn với một nhóm/module báo cáo, một nguồn dữ liệu, đường dẫn file mẫu (Excel/Crystal) và các tham số lọc. Các màn báo cáo dùng chung sẽ đọc cấu hình ở đây để hiển thị đúng cột, tham số lọc và cho phép xem trên lưới, kết xuất Excel hay in.

> _Ảnh minh họa: chờ cung cấp._

Để thiết lập một báo cáo:

1. Vào **Menu → Dữ liệu gốc → Thiết lập báo cáo**.
2. Nhấn **Thêm mới** (hoặc Ctrl+N), nhập **Mã báo cáo** và **Tên báo cáo**.
3. Chọn **Nhóm/module báo cáo**; hệ thống tự điền đường dẫn thư mục file Excel theo nhóm đã chọn.
4. Khai báo **nguồn dữ liệu**, **tham số**, các khóa dịch tên và bật các cờ lọc/chức năng cần dùng.
5. Nhấn **Lưu** (hoặc Ctrl+S).

### Giải thích các trường chính

- **Mã báo cáo:** khóa nhận diện báo cáo, bắt buộc và không trùng. Dùng để lưu, tra cứu và xóa.
- **Nhóm/module báo cáo:** nhóm chứa báo cáo; khi chọn sẽ tự điền đường dẫn thư mục file mẫu.
- **Tên báo cáo (VN):** bắt buộc. Tên tiếng Anh/Hàn hiện được sao theo tên tiếng Việt khi lưu.
- **Nguồn dữ liệu:** nguồn dữ liệu mà báo cáo chạy để lấy số liệu, bắt buộc.
- **Tham số:** bộ tham số truyền cho nguồn dữ liệu; được dùng làm tham số khi xem báo cáo.
- **Khóa dịch tên báo cáo / tên bảng:** khóa dịch để hiển thị tiêu đề đa ngôn ngữ, bắt buộc.
- **Đường dẫn file Excel / Crystal:** đường dẫn tới file mẫu để kết xuất hoặc in.
- **Cờ hiển thị:** cho phép xem trên lưới, cho phép kết xuất Excel, cho phép in.
- **Các cờ lọc (từ ngày, đến ngày, khách hàng, nhà cung cấp, kho, tài khoản...):** quyết định ô lọc nào hiển thị trên màn báo cáo dùng chung.
- **Thứ tự:** thứ tự sắp xếp báo cáo trong danh sách.

### Các nút chức năng

- **Thêm mới (Ctrl+N):** tạo báo cáo mới.
- **Lưu (Ctrl+S):** ghi lại cấu hình báo cáo.
- **Xóa (Ctrl+D):** xóa báo cáo đang chọn; nếu báo cáo đang được sử dụng, hệ thống sẽ chặn xóa.
- **Tải file lên (Upload):** đưa file Excel mẫu lên thư mục báo cáo trên máy chủ. Thao tác này chỉ lưu file mẫu, không tạo/sửa dòng cấu hình báo cáo.

### Lưu ý

> Chọn nhóm/module trước để đường dẫn thư mục file Excel được điền tự động, tránh nhập sai đường dẫn.

> Nguồn dữ liệu và bộ tham số phải khớp với file mẫu, nếu không báo cáo sẽ chạy sai hoặc thiếu số liệu.

> Tải file lên chỉ đưa file mẫu vào thư mục; muốn báo cáo hoạt động vẫn phải khai báo đầy đủ dòng cấu hình và lưu lại.
