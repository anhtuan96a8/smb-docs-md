# Danh mục AQL (AQL List)

**Nghiệp vụ áp dụng:** Khai báo mức chấp nhận chất lượng (AQL) theo khoảng số lượng của lô hàng, dùng để xác định cỡ mẫu cần kiểm và ngưỡng đạt/loại khi lập phiếu kiểm tra chất lượng (IQC/PQC/OQC) trong phân hệ Kiểm soát chất lượng.

> _Ảnh minh họa: chờ cung cấp._

Để khai báo một mức AQL:

1. Vào **Menu → Dữ liệu gốc → Danh mục AQL**.
2. Nhấn **Thêm mới** để mở màn hình nhập.
3. Nhập **Mã AQL** và **Tên (VN)**; nhập các mốc số lượng: **Số lượng từ**, **Số lượng đến**, **Số lượng cần kiểm** và **Số lượng đạt**.
4. Chọn/nhập **Loại AQL** nếu đơn vị phân loại theo tiêu chuẩn lấy mẫu.
5. Nhấn **Lưu** để hoàn tất. Có thể nhấn **Tải lại** để cập nhật danh sách trên lưới.

### Giải thích các trường chính

- **Mã AQL:** mã định danh của mức AQL, tự động viết hoa và không được để trống. Sau khi lưu thì không sửa được mã khi vào chế độ chỉnh sửa (bắt buộc).
- **Tên (VN):** tên mô tả mức AQL bằng tiếng Việt (bắt buộc).
- **Tên (EN) / Tên (KR):** tên tiếng Anh và tiếng Hàn (tùy chọn).
- **Số lượng từ / Số lượng đến:** khoảng số lượng của lô hàng mà mức AQL này áp dụng; phải khác 0 (bắt buộc).
- **Số lượng cần kiểm:** số lượng mẫu phải kiểm trong khoảng lô; phải khác 0 và không được lớn hơn **Số lượng đến** (bắt buộc).
- **Số lượng đạt:** số lượng tối thiểu phải đạt để chấp nhận lô (tùy chọn theo cấu hình hiện tại).
- **Loại AQL:** phân loại mức AQL theo tiêu chuẩn lấy mẫu của đơn vị (tùy chọn).

### Các nút chức năng

- **Thêm mới:** mở màn hình nhập một mức AQL mới.
- **Sửa:** mở mức AQL đã chọn để chỉnh sửa (mã bị khóa).
- **Sao chép:** tạo bản ghi mới dựa trên một mức AQL sẵn có, giữ nguyên các mốc số lượng và yêu cầu nhập mã mới.
- **Xóa:** xóa một mức AQL; có xác nhận trước khi xóa.
- **Xóa (đã chọn):** xóa nhiều mức AQL được tích chọn trên lưới.
- **Lưu:** lưu dữ liệu đã nhập.
- **Xuất Excel:** kết xuất danh sách AQL ra tệp Excel.

### Lưu ý

> Danh mục AQL là dữ liệu gốc được tham chiếu khi lập phiếu kiểm tra chất lượng; nên khai báo đầy đủ các khoảng số lượng để hệ thống xác định đúng cỡ mẫu cần kiểm. Cần bảo đảm **Số lượng cần kiểm** không vượt quá **Số lượng đến** và các khoảng số lượng giữa các mức không chồng lấn.
