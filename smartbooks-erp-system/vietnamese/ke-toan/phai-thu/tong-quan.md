# Kế toán phải thu (Account Receivables — AR)

Kế toán phải thu quản lý công nợ với khách hàng: ghi nhận hóa đơn bán (doanh thu và phải thu), theo dõi số dư tài khoản 131 và các báo cáo công nợ, tuổi nợ, thuế GTGT đầu ra. Dữ liệu AR liên kết với phân hệ Bán hàng (cập nhật hóa đơn đầu ra chuyển sang AR) và với Tiền mặt/Ngân hàng khi thu tiền.

### Cấu trúc sub-module

- **Nhập liệu:** Nhập chứng từ phải thu (hóa đơn bán hàng).
- **Báo cáo:** Chi tiết công nợ khách hàng, Số dư tài khoản 131–138, Bảng kê thuế đầu ra, Hóa đơn GTGT đầu ra, Nợ quá hạn, Tuổi nợ... (xem trang Báo cáo).

### Liên kết phân hệ

- Hóa đơn bán từ **phân hệ Bán hàng** (Cập nhật hóa đơn đầu ra) chuyển sang AR để theo dõi công nợ và doanh thu.
- Việc **thu tiền** khách hàng được ghi nhận ở phân hệ Tiền mặt/Ngân hàng (Cash Management), giảm trừ số dư 131.
- Khi **ghi sổ** chứng từ AR, hệ thống chuyển bút toán doanh thu/thuế sang kế toán tổng hợp (GL) và lên các báo cáo tài chính.

### Trạng thái chứng từ

**Chưa ghi sổ** (sửa/xóa được) và **Đã ghi sổ** (phải bỏ ghi sổ trước khi sửa). Ngày chứng từ phải thuộc kỳ đang mở.

> **Lưu ý:** Nội dung tham chiếu bản hướng dẫn SmartBooks (Windows) vì cùng nghiệp vụ phải thu; nút và thao tác mô tả theo giao diện web.
