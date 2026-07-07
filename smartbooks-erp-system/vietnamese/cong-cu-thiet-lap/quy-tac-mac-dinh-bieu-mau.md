# Quy tắc mặc định biểu mẫu (Form Default Rule)

**Nghiệp vụ áp dụng:** Thiết lập quy tắc tự động điền giá trị mặc định cho các trường trên biểu mẫu nhập liệu khi đáp ứng điều kiện nhất định, giúp giảm thao tác lặp lại và hạn chế nhập sai khi lập chứng từ.

> _Ảnh minh họa: chờ cung cấp._

Màn hình cho phép xem, thêm, sửa và tắt các quy tắc mặc định.

Để thiết lập quy tắc mặc định:

1. Vào **Menu → Công cụ thiết lập → Quy tắc mặc định biểu mẫu**.
2. Nhấn **Thêm mới** để tạo quy tắc, hoặc chọn một quy tắc có sẵn để **Sửa**.
3. Chọn **biểu mẫu áp dụng** và **sự kiện** kích hoạt quy tắc (ví dụ khi người dùng chọn/nhập một trường điều kiện).
4. Khai báo **điều kiện áp dụng** (trường nào bằng giá trị nào) và **giá trị mặc định** sẽ gán cho từng trường.
5. Đặt **thứ tự ưu tiên** và **chế độ ghi đè**, rồi nhấn **Lưu**.

### Giải thích các thành phần chính

- **Biểu mẫu áp dụng:** Màn hình nghiệp vụ mà quy tắc có hiệu lực; chỉ những trường trong danh sách được phép của biểu mẫu đó mới được gán mặc định.
- **Sự kiện kích hoạt:** Thời điểm quy tắc chạy, ví dụ khi thay đổi một trường trên phiếu.
- **Điều kiện áp dụng:** Tập điều kiện (kết hợp AND) quyết định quy tắc có được áp hay không.
- **Giá trị mặc định:** Danh sách trường và giá trị sẽ gán, kèm chế độ ghi đè.
- **Thứ tự ưu tiên:** Khi nhiều quy tắc cùng thỏa, quy tắc ưu tiên cao được áp trước.
- **Chế độ ghi đè:**
  - **Chỉ khi trống:** Chỉ gán khi ô đang để trống.
  - **Luôn ghi đè:** Luôn gán giá trị mặc định.

### Các nút chức năng (web)

- **Thêm mới / Sửa:** Tạo hoặc chỉnh một quy tắc.
- **Tắt (vô hiệu):** Ngừng áp dụng quy tắc mà không cần xóa.
- **Lưu:** Ghi lại quy tắc. Hệ thống kiểm tra tính hợp lệ và chỉ chấp nhận các trường nằm trong danh sách cho phép của biểu mẫu.

> **Lưu ý:** Quy tắc mặc định chỉ hỗ trợ điền nhanh, không thay thế kiểm tra nghiệp vụ. Hệ thống không tự điền mặc định khi phiếu đã được duyệt/release hoặc đã có số chứng từ. Với chế độ "Chỉ khi trống", giá trị chỉ gán khi ô còn trống, tránh ghi đè dữ liệu người dùng đã nhập. Chỉ người có quyền mới được thêm/sửa/tắt quy tắc.
