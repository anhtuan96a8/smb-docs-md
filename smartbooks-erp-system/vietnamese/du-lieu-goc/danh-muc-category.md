# Nhóm phân loại hàng (Category)

**Nghiệp vụ áp dụng:** Phân loại vật tư theo nhóm (category) — một cấp phân loại cấp trên của Loại hàng (Class), dùng để nhóm cơ bản vật tư và phục vụ lọc, tổng hợp báo cáo theo nhóm hàng.

> _Ảnh minh họa: chờ cung cấp._

### Thêm mới, sửa, xóa

1. Vào **Menu → Dữ liệu gốc → Nhóm phân loại hàng**.
2. Nhấn **Thêm mới**, nhập **Mã nhóm** và **Tên nhóm** (tiếng Việt / tiếng Anh).
3. Nhấn **Lưu**.
4. Để **sửa**: chọn một dòng trên lưới, dữ liệu được đưa lên form (mã nhóm khóa lại), chỉnh tên rồi **Lưu**.
5. Để **xóa**: chọn nhóm và nhấn **Xóa**.

### Các trường chính

- **Mã nhóm (Category):** khóa nhận diện nhóm, bắt buộc, khóa lại khi sửa.
- **Tên tiếng Việt / tiếng Anh:** tên mô tả nhóm phân loại, hiển thị theo ngôn ngữ đang dùng.

### Các nút chức năng

- **Thêm mới:** làm mới form để khai báo nhóm mới.
- **Lưu:** ghi nhóm mới hoặc cập nhật nhóm đang sửa.
- **Xóa:** xóa nhóm đang chọn.
- **Xuất Excel:** xuất danh sách nhóm phân loại ra tệp Excel.

> **Phân biệt Category và Loại hàng (Class):** **Category** là phân nhóm cấp trên (chỉ có mã và tên, **không gắn tài khoản**), dùng để nhóm cơ bản và lọc/báo cáo. **Loại hàng (Class)** là phân loại cấp dưới, thuộc một Category, và là nơi **gắn tài khoản hạch toán mặc định** cho mặt hàng. Khi khai báo vật tư, chọn Class để hệ thống lấy đúng bộ tài khoản.

> **Lưu ý:** Không xóa được Category đang được Loại hàng (Class) hoặc vật tư sử dụng.
