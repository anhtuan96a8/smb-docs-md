# Loại hàng (Class)

**Nghiệp vụ áp dụng:** Phân loại vật tư theo loại hàng (Class) và gắn tài khoản hạch toán mặc định cho vật tư. Loại hàng là phân loại cấp dưới thuộc một Nhóm phân loại (Category): mỗi loại hàng nằm trong một Category cha, và chính tại đây khai báo sẵn tài khoản kho, tài khoản giá vốn, tài khoản doanh thu để khi khai báo vật tư chỉ cần chọn loại hàng là hệ thống lấy đúng cấu hình hạch toán.

> _Ảnh minh họa: chờ cung cấp._

### Các bước thao tác

1. Vào **Menu → Dữ liệu gốc → Loại hàng**.
2. Nhấn **Thêm mới**, nhập **Mã loại hàng**.
3. Chọn **Nhóm phân loại (Category)** cha bằng nút tra cứu (F3).
4. Chọn ba tài khoản mặc định: **Tài khoản kho**, **Tài khoản giá vốn**, **Tài khoản doanh thu** bằng nút tra cứu (F3).
5. Nhập tên/mô tả tiếng Việt và tiếng Anh nếu cần.
6. Nhấn **Lưu**.
7. Để **sửa**: chọn dòng trên danh sách (hoặc nhập lại mã đã có), chỉnh mô tả/tài khoản rồi **Lưu**. Mã loại hàng bị khóa khi sửa.
8. Để **xóa**: chọn loại hàng và nhấn **Xóa**. Hệ thống chặn nếu loại hàng đang được gán cho vật tư.

### Các trường chính

- **Mã loại hàng:** khóa chính, bắt buộc, không sửa được sau khi lưu.
- **Nhóm phân loại (Category):** bắt buộc, phải là Category đã có trong danh mục. Xác định loại hàng thuộc nhánh phân loại nào.
- **Tài khoản kho:** bắt buộc, phải là tài khoản hợp lệ; dùng làm tài khoản hạch toán tồn kho cho vật tư thuộc loại hàng này.
- **Tài khoản giá vốn:** bắt buộc, tài khoản hạch toán giá vốn hàng bán.
- **Tài khoản doanh thu:** bắt buộc, tài khoản hạch toán doanh thu bán hàng.
- **Mô tả (VN/EN):** tùy chọn, tên gọi loại hàng.

### Các nút chức năng

- **Thêm mới:** làm mới form để nhập loại hàng mới.
- **Lưu:** ghi thêm hoặc cập nhật loại hàng.
- **Xóa:** xóa loại hàng đang chọn (chỉ khi chưa gán cho vật tư).
- **Xuất Excel:** kết xuất danh sách loại hàng ra tệp Excel.

> **Lưu ý:** Quan hệ là Category (cha) → Loại hàng (con). Loại hàng được chọn khi khai báo vật tư trong Danh mục vật tư, nhờ đó các bút toán nhập/xuất kho và bán hàng của vật tư tự lấy đúng tài khoản kho, giá vốn, doanh thu đã cấu hình ở đây.
