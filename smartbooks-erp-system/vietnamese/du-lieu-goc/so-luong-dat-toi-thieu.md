# Số lượng đặt tối thiểu (MOQ)

**Nghiệp vụ áp dụng:** Khai báo số lượng đặt hàng tối thiểu (Minimum Order Quantity) và thời gian giao hàng theo từng cặp **Mặt hàng + Nhà cung cấp**, phục vụ phân hệ Mua hàng. Một mặt hàng có thể có nhiều nhà cung cấp; với mỗi nhà cung cấp khai riêng số lượng tối thiểu, đơn vị tính và thời gian giao, và đánh dấu một nhà cung cấp làm mặc định.

> _Ảnh minh họa: chờ cung cấp._

### Các bước thao tác

1. Vào **Menu → Dữ liệu gốc → Số lượng đặt tối thiểu**.
2. Nhấn **Thêm mới** để mở cửa sổ nhập.
3. Chọn **Nhà cung cấp** và **Mặt hàng** bằng nút tra cứu (F3). Khi chọn mặt hàng, đơn vị tính mặc định của mặt hàng được điền sẵn.
4. Nhập **Số lượng đặt tối thiểu**, **Thời gian giao (Leadtime)**, chọn **Đơn vị tính** và tích **Nhà cung cấp mặc định** nếu cần.
5. Nhấn **Lưu**.
6. Để **sửa**: mở dòng cần sửa, chỉnh số lượng/leadtime rồi **Lưu**.
7. Để **xóa**: tích chọn một hoặc nhiều dòng rồi nhấn **Xóa**.

### Nhập/xuất theo Excel

- **Tải mẫu:** lấy tệp mẫu để điền dữ liệu.
- **Nhập từ Excel:** tải lên tệp Excel; hệ thống kiểm tra trước khi ghi. Nhà cung cấp và mặt hàng phải tồn tại trong danh mục, cặp Mặt hàng + Nhà cung cấp không được trùng trong tệp, và đơn vị tính (nếu nhập) phải hợp lệ với mặt hàng. Nếu còn dòng lỗi thì không cho ghi dữ liệu.
- **Xuất Excel:** kết xuất danh sách MOQ ra tệp Excel.

### Các trường chính

- **Mặt hàng:** bắt buộc, chọn từ danh mục vật tư.
- **Nhà cung cấp:** bắt buộc, chọn từ danh mục nhà cung cấp.
- **Số lượng đặt tối thiểu (MOQ):** số lượng ít nhất phải đặt cho mỗi lần mua.
- **Đơn vị tính:** đơn vị áp dụng cho số lượng, phải hợp lệ với mặt hàng.
- **Thời gian giao (Leadtime):** số ngày dự kiến nhà cung cấp giao hàng.
- **Nhà cung cấp mặc định:** đánh dấu nhà cung cấp ưu tiên cho mặt hàng.

### Các nút chức năng

- **Thêm mới / Lưu / Xóa:** quản lý dòng MOQ.
- **Tải mẫu / Nhập từ Excel / Xuất Excel:** nhập xuất dữ liệu hàng loạt.

> **Lưu ý:** MOQ khai theo cặp **Mặt hàng + Nhà cung cấp** (không theo khách hàng), dùng để kiểm soát số lượng mua tối thiểu và tham chiếu thời gian giao khi lập đơn mua hàng.
