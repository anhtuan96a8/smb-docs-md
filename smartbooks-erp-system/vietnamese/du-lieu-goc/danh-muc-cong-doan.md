# Danh mục công đoạn (Operation)

**Nghiệp vụ áp dụng:** Khai báo các công đoạn (còn gọi là job center) trong quy trình sản xuất. Công đoạn được dùng khi khai báo định mức (BOM), khi lập lệnh sản xuất và khi theo dõi chuyển công đoạn, giúp báo cáo tiến độ và sản lượng theo từng công đoạn.

> _Ảnh minh họa: chờ cung cấp._

Để khai báo công đoạn:

1. Vào **Menu → Dữ liệu gốc → Danh mục công đoạn**.
2. Nhấn **Thêm mới**, nhập **Mã công đoạn** và **Tên công đoạn**.
3. Nếu là công đoạn gia công ngoài, chọn **Loại công đoạn** là gia công ngoài, rồi nhấn **F3** (hoặc nút chọn) tại ô **Nhà thầu phụ** để chọn nhà cung cấp; có thể chọn nhiều nhà thầu.
4. Chọn **Trung tâm làm việc (work center)**, **Trung tâm chi phí**, các **kho** (thành phẩm, hàng lỗi, kho tự động xuất) nếu cần bằng phím **F3** tại từng ô.
5. Nhập **Thứ tự công đoạn**, **Thời gian định mức** nếu quản lý theo trình tự, đánh dấu **Hiệu lực**.
6. Nhấn **Lưu**.

### Giải thích các trường chính

- **Mã công đoạn:** khóa nhận diện công đoạn, không trùng, không đổi sau khi lưu (bắt buộc).
- **Tên công đoạn:** tên hiển thị; có thể nhập thêm tên tiếng Anh, tiếng Hàn (tên chính bắt buộc).
- **Thứ tự công đoạn (STT):** vị trí trong trình tự sản xuất, không được nhỏ hơn 0 (tùy chọn).
- **Loại công đoạn:** phân biệt công đoạn nội bộ và công đoạn gia công ngoài (tùy chọn).
- **Nhà thầu phụ:** chỉ dùng cho công đoạn gia công ngoài; khi đã chọn loại gia công ngoài thì bắt buộc chọn ít nhất một nhà thầu.
- **Trung tâm làm việc / Trung tâm chi phí:** gắn công đoạn với máy/tổ sản xuất và bộ phận chịu chi phí, chọn qua F3 (tùy chọn).
- **Kho thành phẩm / kho hàng lỗi / kho tự động xuất:** kho mặc định phát sinh khi ghi nhận sản lượng tại công đoạn, chọn qua F3 (tùy chọn).
- **Thời gian định mức:** thời gian chuẩn để thực hiện công đoạn (tùy chọn).
- **Hiệu lực:** chỉ công đoạn còn hiệu lực mới xuất hiện trong danh sách chọn ở BOM, lệnh sản xuất và báo cáo (tùy chọn).

### Các nút chức năng

- **Thêm mới:** mở màn nhập một công đoạn mới.
- **Sao chép:** tạo công đoạn mới dựa trên một công đoạn có sẵn (mã để trống để nhập lại).
- **Sửa:** mở công đoạn đang chọn để chỉnh sửa; không đổi được mã.
- **Xóa / Xóa nhiều dòng:** xóa công đoạn đang chọn hoặc các dòng đã tick.
- **Lưu:** ghi lại công đoạn.
- **Xuất Excel:** kết xuất danh sách công đoạn đang hiển thị ra Excel.

### Lưu ý

> Nhà thầu phụ chỉ mở khi loại công đoạn là gia công ngoài; hệ thống chặn lưu nếu chưa chọn nhà thầu.

> Thay đổi kho mặc định của công đoạn có thể ảnh hưởng đến các BOM và lệnh sản xuất đang tham chiếu công đoạn đó; nên kiểm tra trước khi sửa.

> Nên đánh dấu ngừng hiệu lực thay vì xóa nếu công đoạn đã được dùng trong BOM hoặc lệnh sản xuất.
