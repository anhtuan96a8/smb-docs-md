# Lớp tài khoản / Nhóm tài khoản (Account Class)

**Nghiệp vụ áp dụng:** Khai báo nhóm tài khoản (mã 3 chữ số, thường theo tài khoản cấp 1 — nhóm 1/2/3...) để phân loại và gom nhóm các tài khoản chi tiết. Nhóm tài khoản cấp dữ liệu phân loại cho Danh mục tài khoản và phục vụ gom nhóm khi lên sổ/báo cáo.

<figure><img src="../../.gitbook/assets/gl-lop-tai-khoan.png" alt=""><figcaption></figcaption></figure>

Để khai báo nhóm tài khoản:

1. Vào **Menu → Kế toán → Tổng hợp → Lớp tài khoản** (Danh mục nhóm tài khoản).
2. Nhấn **Thêm mới** để mở form trắng.
3. Nhập **Mã nhóm** (đúng **3 chữ số**, ví dụ 111, 331) và **Tên nhóm** theo cả ba ngôn ngữ **VN / EN / KR**.
4. Nhấn **Lưu**.

Để sửa: chọn dòng trên lưới, thông tin đổ lên form (mã nhóm bị khóa), chỉnh tên rồi **Lưu**. Nếu gõ lại một mã nhóm đã tồn tại vào ô mã, hệ thống tự chuyển sang chế độ sửa dòng đó. Để xóa: chọn dòng và nhấn **Xóa**.

### Giải thích các cột

- **Mã nhóm:** Khóa chính, bắt buộc, phải đúng 3 chữ số. Không sửa được sau khi đã tạo.
- **Tên nhóm (VN):** Tên tiếng Việt, bắt buộc.
- **Tên nhóm (EN):** Tên tiếng Anh, bắt buộc.
- **Tên nhóm (KR):** Tên tiếng Hàn, bắt buộc.

### Các nút chức năng

- **Thêm mới:** Mở form trắng để nhập nhóm tài khoản mới (yêu cầu quyền tạo).
- **Lưu:** Ghi mới hoặc cập nhật nhóm; hệ thống kiểm tra mã đúng 3 ký tự và đủ ba tên VN/EN/KR (yêu cầu quyền cập nhật).
- **Xóa:** Xóa nhóm đang chọn (yêu cầu quyền xóa).

### Ví dụ nhóm tài khoản

111 Tiền mặt, 112 Tiền gửi ngân hàng, 113 Tiền đang chuyển, 131 Phải thu khách hàng, 133 Thuế GTGT được khấu trừ, 141 Tạm ứng, 152 Nguyên liệu vật liệu, 153 Công cụ dụng cụ, 154 Chi phí SXKD dở dang, 155 Thành phẩm, 156 Hàng hóa, 157 Hàng gửi đi bán, 211 TSCĐ hữu hình, 213 TSCĐ vô hình, 214 Hao mòn TSCĐ, 331 Phải trả người bán... (theo hệ thống tài khoản của đơn vị).

> **Lưu ý:** Nên khai báo nhóm tài khoản trước khi khai báo Danh mục tài khoản. Cần thận trọng khi xóa nhóm đang được các tài khoản chi tiết tham chiếu, vì có thể để lại tài khoản trỏ vào nhóm đã xóa.

> **Liên kết phân hệ:** Mã nhóm được chọn ở cột **Nhóm TK** khi khai báo từng tài khoản trong Danh mục tài khoản, và dùng để gom nhóm khi lên sổ/báo cáo.
