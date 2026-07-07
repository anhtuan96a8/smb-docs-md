# Tiền mặt & Ngân hàng (Cash Management — CA)

Phân hệ Tiền mặt & Ngân hàng quản lý thu, chi qua quỹ tiền mặt (TK 111) và tài khoản ngân hàng (TK 112): phiếu thu, phiếu chi, báo nợ/báo có ngân hàng, đánh giá chênh lệch tỷ giá cuối kỳ và các sổ quỹ/sổ ngân hàng. Thu/chi liên kết với công nợ phải thu (AR) và phải trả (AP).

### Cấu trúc sub-module

- **Danh mục:** Danh mục phòng ban, Danh mục chức vụ, Danh mục nhân viên.
- **Nhập liệu:** Phiếu chi tiền mặt, Phiếu chi ngân hàng, Phiếu thu tiền mặt, Phiếu thu ngân hàng.
- **Xử lý:** Chênh lệch tỷ giá (đánh giá lại số dư ngoại tệ cuối kỳ).
- **Báo cáo:** Sổ quỹ tiền mặt, Sổ ngân hàng, In phiếu thu/chi, Nhật ký thu/chi... (xem trang Báo cáo).

### Liên kết phân hệ

- **Phiếu chi** thanh toán công nợ có thể liên kết chứng từ **Phải trả (AP)** để giảm số dư 331.
- **Phiếu thu** tiền khách hàng có thể liên kết chứng từ **Phải thu (AR)** để giảm số dư 131.
- Khi **ghi sổ** phiếu thu/chi, hệ thống chuyển bút toán sang kế toán tổng hợp (GL).

### Trạng thái chứng từ

**Chưa ghi sổ** (sửa/xóa được) và **Đã ghi sổ** (phải bỏ ghi sổ trước khi sửa). Ngày chứng từ phải thuộc kỳ đang mở.

> **Lưu ý:** Nội dung tham chiếu bản hướng dẫn SmartBooks (Windows) vì cùng nghiệp vụ tiền mặt/ngân hàng; giao diện web tách thành các màn riêng cho tiền mặt và ngân hàng.
