# Cấu hình nhóm hàng (Class Config)

**Nghiệp vụ áp dụng:** Cấu hình bộ tài khoản hạch toán chi tiết theo tổ hợp **Nhóm hàng + Kho + Loại nghiệp vụ kho**. Đây là lớp ghi đè chi tiết bộ tài khoản mặc định, dùng khi duyệt nghiệp vụ kho và tính giá.

> _Ảnh minh họa: chờ cung cấp._

Màn hình gồm danh sách cấu hình, hộp thoại thêm/sao chép và chức năng nhập từ Excel.

Để cấu hình nhóm hàng:

1. Vào **Menu → Công cụ thiết lập → Cấu hình nhóm hàng**.
2. Nhấn **Thêm mới** (hoặc **Sao chép dòng** từ một cấu hình có sẵn).
3. Chọn tổ hợp **Nhóm hàng (Class)**, **Kho (Site)**, **Loại nghiệp vụ (Movement Type)**.
4. Gán các **tài khoản** tương ứng và tích cờ **Ghi sổ sang GL** nếu cần.
5. Nhấn **Lưu**. Có thể sửa trực tiếp trên dòng (inline) và **Lưu** từng dòng.

### Giải thích các trường chính

- **Nhóm hàng (Class) / Kho (Site) / Loại nghiệp vụ (Movement Type):** Tổ hợp khóa xác định cấu hình; ba trường này không được trùng.
- **Tài khoản kho (Inventory):** Tài khoản tồn kho.
- **Giá vốn (COGS):** Tài khoản giá vốn hàng bán.
- **Doanh thu (Revenue):** Tài khoản doanh thu.
- **Bán thành phẩm / dở dang (WIP):** Tài khoản chi phí sản xuất dở dang.
- **Tài khoản tạm (Temp):** Tài khoản trung gian.
- **Ghi sổ sang GL:** Cờ đánh dấu có ghi bút toán sang sổ cái hay không.

### Các nút chức năng (web)

- **Thêm mới / Sao chép dòng:** Tạo cấu hình mới. Cần quyền tạo.
- **Sửa (inline) / Lưu:** Chỉnh và ghi từng dòng. Cần quyền cập nhật.
- **Xóa / Xóa nhiều dòng:** Xóa một hoặc nhiều cấu hình đã chọn. Cần quyền xóa.
- **Tải mẫu (Template) / Nhập Excel:** Tải file mẫu, nhập hàng loạt cấu hình từ Excel. Hệ thống kiểm tra dữ liệu trước khi nạp và chỉ cho nhập khi không có lỗi.

### Nhập từ Excel

File nhập theo mẫu có các cột cấu hình gồm mô tả, nhóm hàng, loại nghiệp vụ, kho và các tài khoản (kho, giá vốn, doanh thu, dở dang, tạm) cùng cờ ghi sổ GL. Hệ thống kiểm tra: không trùng tổ hợp Nhóm hàng + Kho + Loại nghiệp vụ (cả trong file lẫn dữ liệu đã có), loại nghiệp vụ và các tài khoản phải tồn tại trong danh mục.

> **Lưu ý:** Đây là lớp ghi đè chi tiết bộ tài khoản mặc định khai ở danh mục Loại hàng (Class), cho phép định tài khoản theo từng kho và từng loại nghiệp vụ. Khi duyệt nghiệp vụ kho và tính giá, hệ thống lấy tài khoản theo cấu hình này, nên sai sót sẽ ảnh hưởng trực tiếp đến bút toán. Khi lưu, hệ thống kiểm tra tổ hợp khóa không được trùng và các tài khoản phải hợp lệ. Chỉ người có quyền mới thao tác được.
