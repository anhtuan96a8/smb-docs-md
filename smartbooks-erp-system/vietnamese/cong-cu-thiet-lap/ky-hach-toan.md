# Kỳ hạch toán (ERP Posting Period)

**Nghiệp vụ áp dụng:** Khai báo và quản lý danh sách kỳ hạch toán theo tháng; mở kỳ, đóng kỳ, hoặc khóa kỳ để kiểm kê theo kho. Trạng thái kỳ kiểm soát việc phát sinh và ghi sổ chứng từ trong kỳ đó.

> _Ảnh minh họa: chờ cung cấp._

Màn hình gồm danh sách các kỳ và hộp thoại thêm/sửa kỳ.

Để quản lý kỳ hạch toán:

1. Vào **Menu → Công cụ thiết lập → Kỳ hạch toán**.
2. Nhấn **Thêm mới**, chọn **tháng** của kỳ; hệ thống tự sinh **Mã kỳ** và **Tên kỳ**.
3. Chọn **Trạng thái kỳ** và nhập các khoảng ngày áp dụng nếu cần.
4. Nhấn **Lưu**.

### Giải thích các trường chính

- **Mã kỳ / Tên kỳ:** Sinh tự động theo tháng đã chọn; không cần nhập tay.
- **Trạng thái kỳ:** Gồm ba trạng thái:
  - **Đang mở (Open):** Cho phép phát sinh và ghi sổ chứng từ trong kỳ.
  - **Đóng kỳ (Closing Period):** Trạng thái mặc định khi tạo mới; hạn chế thao tác chứng từ trong kỳ.
  - **Khóa để kiểm kê (Lock For Stock Check):** Khóa kỳ phục vụ kiểm kê, có thể khóa theo từng kho.
- **Kho (Warehouse):** Chỉ dùng khi khóa để kiểm kê theo kho cụ thể; hệ thống kiểm tra kho phải tồn tại.
- **Các khoảng ngày:** Ngày hạch toán, ngày chứng từ, ngày đến hạn áp dụng cho kỳ.

### Các nút chức năng (web)

- **Thêm mới / Sao chép:** Tạo kỳ mới hoặc chép từ kỳ có sẵn.
- **Sửa:** Chỉnh một kỳ đã tạo.
- **Xóa / Xóa nhiều dòng:** Xóa một hoặc nhiều kỳ đã chọn.
- **Lưu:** Ghi lại kỳ. Cần quyền tương ứng.

> **Lưu ý:** Đóng kỳ hoặc khóa kỳ ảnh hưởng đến toàn bộ nghiệp vụ phát sinh trong kỳ — chỉ đóng khi đã hoàn tất kiểm tra số liệu. Hệ thống ràng buộc: không cho mở lại một kỳ khi vẫn còn kỳ sau đang ở trạng thái khác "Đang mở", và không cho xóa kỳ khi còn kỳ lớn hơn chưa mở. Muốn sửa chứng từ trong kỳ đã đóng phải mở lại kỳ trước. Chỉ người có quyền mới được thêm/sửa/xóa kỳ.
