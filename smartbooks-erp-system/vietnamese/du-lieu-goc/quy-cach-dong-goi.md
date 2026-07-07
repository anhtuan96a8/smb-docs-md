# Quy cách đóng gói

**Nghiệp vụ áp dụng:** Khai báo quy cách đóng gói cho từng mặt hàng theo khách hàng và đơn vị đóng gói (số lượng trên mỗi thùng, quy cách, cấp đóng gói...) phục vụ đóng gói, giao hàng và in nhãn/barcode.

> _Ảnh minh họa: chờ cung cấp._

Mỗi dòng quy cách được xác định theo bộ ba: **Khách hàng + Mặt hàng + Đơn vị đóng gói**. Với cùng một khách hàng và mặt hàng, chỉ một dòng được đặt làm mặc định; khi bạn đặt một dòng là mặc định, các dòng còn lại của cùng khách hàng và mặt hàng đó sẽ tự chuyển thành không mặc định.

### Thêm mới

1. Vào **Menu → Dữ liệu gốc → Quy cách đóng gói**.
2. Nhấn **Thêm mới**.
3. Chọn **Khách hàng** (F3), chọn **Mặt hàng** (F3). Khi rời khỏi ô mặt hàng, hệ thống tự lấy thông tin mặt hàng và đơn vị tính gốc.
4. Chọn **Đơn vị đóng gói** và nhập các thông số quy cách.
5. Nhấn **Lưu**.

### Sửa

1. Chọn dòng cần sửa trên danh sách để nạp thông tin lên biểu mẫu (khóa Khách hàng/Mặt hàng/Đơn vị đóng gói không đổi được).
2. Chỉnh sửa các thông số quy cách, nhấn **Lưu**.

### Xóa

1. Chọn dòng cần xóa, nhấn nút xóa và xác nhận.

### Các trường chính

- **Khách hàng:** khách hàng áp dụng quy cách này (bắt buộc).
- **Mặt hàng:** mặt hàng cần khai báo quy cách (bắt buộc).
- **Mã/Tên mặt hàng của khách:** mã và tên mặt hàng theo cách gọi của khách hàng, dùng khi in nhãn cho khách.
- **Đơn vị đóng gói:** đơn vị dùng để đóng gói, ví dụ thùng/hộp (bắt buộc).
- **Đơn vị gốc:** đơn vị tính gốc của mặt hàng, lấy tự động từ mặt hàng.
- **Số lượng đóng gói:** số lượng hàng trên mỗi đơn vị đóng gói.
- **Quy cách đóng gói:** quy cách/kích thước của đơn vị đóng gói.
- **Số lượng trong (inner):** số lượng của gói trong; có thể có thêm lớp trong phụ.
- **Số lượng thùng ngoài / Quy cách thùng ngoài:** số lượng và quy cách của thùng ngoài cùng.
- **Cấp đóng gói:** cấp/lớp đóng gói.
- **Mã linh kiện, Mã/Mã hàng nhà cung cấp:** thông tin tham chiếu dùng cho nhãn.
- **Mặc định:** đánh dấu quy cách mặc định cho khách hàng + mặt hàng.
- **Hiệu lực:** trạng thái đang sử dụng của quy cách.

### Các nút chức năng

- **Thêm mới / Lưu / Xóa:** thêm, lưu và xóa dòng quy cách.
- **Sao chép dòng:** nhân bản một dòng để tạo quy cách tương tự (cần đổi khóa Khách hàng/Mặt hàng/Đơn vị đóng gói trước khi lưu để tránh trùng).
- **Xuất Excel:** xuất danh sách quy cách đang hiển thị ra tệp Excel.

> **Lưu ý:** Không được để trùng bộ ba Khách hàng + Mặt hàng + Đơn vị đóng gói; nếu trùng, hệ thống sẽ báo lỗi khi lưu.
