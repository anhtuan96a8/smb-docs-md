# Nhập chứng từ phải thu (Hóa đơn bán hàng)

**Nghiệp vụ áp dụng:** Ghi nhận hóa đơn bán hàng hóa, thành phẩm hoặc cung cấp dịch vụ cho khách hàng — ghi doanh thu, thuế GTGT đầu ra và theo dõi công nợ phải thu (TK 131). Có thể liên kết hóa đơn điện tử khi phát hành qua phân hệ Hóa đơn điện tử.

> **Ví dụ nghiệp vụ:** _(Dùng dữ liệu thật từ ảnh khi có ảnh.)_ Ví dụ minh họa: hóa đơn bán hàng — Nợ TK 131 / Có TK 511 (doanh thu) và Có TK 33311 (thuế GTGT đầu ra).

<figure><img src="../../.gitbook/assets/ar-nhap-chung-tu-phai-thu.png" alt=""><figcaption></figcaption></figure>

### Bố cục màn hình

Phần **Thông tin chung** (khách hàng, hóa đơn, tài khoản công nợ, tiền tệ) và các tab **Chi tiết** (dòng doanh thu, số lượng, đơn giá, thuế) và **Chi tiết thuế** (bảng thuế GTGT đầu ra theo dòng).

### Các bước nhập một hóa đơn bán

1. Nhấn **Thêm mới**. **Số chứng từ** = `<NEW>` (sinh khi lưu; F3 để tra phiếu cũ). **Ngày chứng từ** = hôm nay, **Kỳ** tự điền.
2. Kiểm tra **Ngày chứng từ**, **Kỳ kế toán** (thuộc kỳ đang mở).
3. Chọn **Mã khách hàng** (F3). Hệ thống tự điền **Tên KH**, gợi ý **Tài khoản công nợ (131)**, **Loại tiền**, **Phương thức thanh toán**. Nếu chưa có KH, nhấn **Tạo mới KH** để thêm nhanh.
4. Nhập thông tin hóa đơn: **Số hóa đơn**, **Ngày hóa đơn**, **Mẫu số**, **Sêri**. Nếu phát hành qua HĐĐT, nhấn **F3** ở ô Hóa đơn điện tử để chọn hóa đơn liên quan.
5. Kiểm tra **Loại tiền**, **Tỷ giá** (VND = 1); nhập **Diễn giải VN/EN/KR**.
6. Nhập từng dòng ở tab **Chi tiết**:
   - **Tài khoản doanh thu** (bên Có) — F3 để tra.
   - **Mã vật tư/dịch vụ**, **Số lượng**, **ĐVT**, **Đơn giá** → hệ thống tự tính **Thành tiền**.
   - **Thuế suất GTGT đầu ra** → hệ thống tự tính **Tiền thuế**.
   - **Mã chi phí / vụ việc / lợi nhuận** (dimension) nếu cần cho báo cáo quản trị.
7. Kiểm tra tab **Chi tiết thuế** (số HĐ, sêri, thuế suất, trị giá trước thuế, tiền thuế).
8. Kiểm tra **Tổng chưa thuế / Tổng thuế / Tổng tiền** rồi nhấn **Lưu**.
9. Nhấn **Ghi sổ (Rlsed)** khi hoàn tất.

### Giải thích các trường

- **Thông tin chung:** Số chứng từ, Ngày/Kỳ, Mã/Tên khách hàng, Tài khoản công nợ (131), Hóa đơn điện tử (F3), Số HĐ/Ngày HĐ/Mẫu số/Sêri, Phương thức thanh toán, Loại tiền/Tỷ giá, Diễn giải VN/EN/KR, Tổng (chưa thuế/thuế/tổng tiền — tự cộng).
- **Tab Chi tiết:** Tài khoản doanh thu, Mã vật tư, Số lượng, ĐVT, Đơn giá, Thành tiền, Thuế suất, Tiền thuế, Mã chi phí/vụ việc/lợi nhuận.
- **Tab Chi tiết thuế:** Số HĐ, Sêri, Mẫu HĐ, Ngày HĐ, Thuế suất, Trị giá trước thuế, Tiền thuế.

> **Cách tính thuế mỗi dòng:** Tiền thuế (nguyên tệ) = Thuế suất × Thành tiền ÷ 100; Tiền thuế (VND) = Tiền thuế nguyên tệ × Tỷ giá. Tổng = tổng thành tiền + tổng thuế.

### Nút chức năng (giao diện web)

**Thêm mới**, **Sao chép**, **Xóa**, **Lưu**, **Ghi sổ** (Rlsed), **Bỏ ghi sổ** (Unrelease), **Tạo mới KH**, **In**, **Xuất Excel**, **Đóng**. Phím tắt: **Ctrl+Shift+S** = Lưu, **Ctrl+Alt+N** = Thêm mới. Khi đã Ghi sổ, form/lưới bị khóa sửa.

> **Hệ thống tự kiểm tra khi Lưu:**
> - Kỳ không đóng; ngày chứng từ thuộc đúng kỳ.
> - Bắt buộc: mã khách hàng, loại tiền, tỷ giá, phương thức thanh toán, tài khoản công nợ.
> - Với hóa đơn bán, **số hóa đơn và sêri bắt buộc** để kiểm soát trùng hóa đơn.
> - Phải có ít nhất một dòng chi tiết; tài khoản doanh thu trên dòng hợp lệ; số tiền/thuế không âm.

> **Lưu ý:** Khi **Ghi sổ**, hệ thống chuyển bút toán doanh thu/thuế/phải thu sang sổ cái (GL); nếu hóa đơn gắn HĐĐT, việc phát hành điện tử được xử lý theo phân hệ Hóa đơn điện tử. Chứng từ đã ghi sổ phải **Bỏ ghi sổ** trước khi sửa.

> **Liên kết phân hệ:** Phần lớn hóa đơn bán có thể chuyển tự động từ phân hệ Bán hàng (Cập nhật hóa đơn đầu ra) sang AR.
