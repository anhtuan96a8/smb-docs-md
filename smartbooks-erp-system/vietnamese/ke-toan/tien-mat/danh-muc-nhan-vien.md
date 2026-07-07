# Danh mục nhân viên (Employee List)

**Nghiệp vụ áp dụng:** Khai báo danh mục nhân viên để dùng trong phiếu thu/chi (người nhận/nộp tiền), tạm ứng, hoàn ứng và theo dõi công nợ tạm ứng theo từng nhân viên. Mỗi nhân viên gắn với một phòng ban và một chức vụ.

<figure><img src="../../.gitbook/assets/ca-danh-muc-nhan-vien.png" alt=""><figcaption></figcaption></figure>

Để khai báo nhân viên:

1. Vào **Menu → Kế toán → Tiền mặt → Danh mục nhân viên**.
2. Nhấn **Thêm mới** để mở form trắng.
3. Nhập **Mã nhân viên** và **Tên nhân viên**.
4. Chọn **Phòng ban** và **Chức vụ**: gõ mã trực tiếp hoặc nhấn **F3** tại ô để mở bảng tra cứu danh mục phòng ban/chức vụ và chọn.
5. Nhập thêm **Điện thoại**, **Địa chỉ** nếu cần.
6. Nhấn **Lưu**.

Để sửa: chọn dòng trên lưới, thông tin đổ lên form (mã nhân viên bị khóa), chỉnh sửa rồi **Lưu**. Để xóa: chọn dòng và nhấn **Xóa**.

### Giải thích trường chính

- **Mã nhân viên:** Khóa chính, bắt buộc, không trùng.
- **Tên nhân viên:** Bắt buộc nhập.
- **Phòng ban:** Chọn từ Danh mục phòng ban; hệ thống kiểm tra mã phòng ban phải tồn tại khi lưu.
- **Chức vụ:** Chọn từ Danh mục chức vụ; hệ thống kiểm tra mã chức vụ phải tồn tại khi lưu.
- **Điện thoại, Địa chỉ:** Thông tin liên hệ, không bắt buộc.

### Các nút chức năng

- **Thêm mới:** Mở form trắng để nhập nhân viên mới (yêu cầu quyền tạo).
- **Lưu:** Ghi mới hoặc cập nhật nhân viên (yêu cầu quyền cập nhật).
- **Xóa:** Xóa nhân viên đang chọn (yêu cầu quyền xóa).
- **Xuất Excel:** Kết xuất danh sách nhân viên đang hiển thị ra tệp Excel.
- **F3 (tại ô Phòng ban / Chức vụ):** Mở bảng tra cứu để chọn nhanh phòng ban, chức vụ đã khai báo.

> **Lưu ý:** Phòng ban và chức vụ phải được khai báo trước tại Danh mục phòng ban và Danh mục chức vụ; nếu nhập mã chưa tồn tại, hệ thống báo lỗi và không lưu được.

> **Liên kết phân hệ:** Mã nhân viên được chọn trên phiếu thu/chi khi theo dõi người nhận/nộp tiền, tạm ứng và hoàn ứng.
