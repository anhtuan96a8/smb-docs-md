# Phiếu chi tiền mặt (Cash Payment)

**Nghiệp vụ áp dụng:** Ghi nhận các khoản chi từ quỹ tiền mặt (TK 111): chi thanh toán nhà cung cấp, chi lương, chi mua vật tư, chi tạm ứng, hoàn ứng. Có thể chọn hóa đơn phải trả (AP) để tự nạp nội dung thanh toán.

> **Ví dụ nghiệp vụ:** _(Dùng dữ liệu thật từ ảnh khi có ảnh.)_ Ví dụ minh họa: chi tiền mặt thanh toán nhà cung cấp theo hóa đơn — Nợ TK 3311 / Có TK 1111, số tiền 2.664.000đ.

<figure><img src="../../.gitbook/assets/ca-phieu-chi-tien-mat.png" alt=""><figcaption></figcaption></figure>

### Các bước nhập phiếu chi

1. Nhấn **Thêm mới**. Hệ thống đặt **Ngày chứng từ** = hôm nay, **Kỳ** = MMyyyy, **Loại tiền** = VND, **Tỷ giá** = 1, và tự lấy **Tài khoản tiền** mặc định (TK 111). **Số chứng từ** = `<NEW>` (F3 để tra phiếu cũ).
2. Kiểm tra **Ngày chứng từ**, **Kỳ** (thuộc kỳ đang mở), **Tài khoản tiền** (111 — tiền mặt).
3. Nhập **Người nhận tiền**, **Địa chỉ**, **Lý do chi VN/EN/KR**.
4. **Nếu chi thanh toán công nợ nhà cung cấp:** nhấn **Xem/Chọn** để mở danh sách **hóa đơn phải trả (AP)** theo khoảng ngày → chọn hóa đơn cần thanh toán. Hệ thống nạp các dòng và loại tiền/tỷ giá từ hóa đơn AP vào phiếu chi.
5. **Nếu chi trực tiếp:** nhập từng dòng chi tiết — **Tài khoản đối ứng** (bên Nợ), **Số tiền**, thông tin hóa đơn/thuế nếu có, **Mã nhân viên/KH/NCC** để theo dõi.
6. Kiểm tra **Tổng tiền** rồi nhấn **Lưu**.
7. Nhấn **Ghi sổ (Rlsed)** khi đã duyệt chi.

### Giải thích các trường

- **Thông tin chung (Header):**
  - Số chứng từ / Ngày / Kỳ.
  - Người nhận tiền / Địa chỉ.
  - Tài khoản tiền (111) / Loại tiền / Tỷ giá.
  - Chứng từ phải trả liên kết: số hóa đơn AP đã chọn (khi thanh toán công nợ).
  - Lý do chi VN/EN/KR.
- **Lưới chi tiết:** Tài khoản đối ứng, Diễn giải dòng, Số tiền, Thuế suất/Tiền thuế (nếu có), Số HĐ/Sêri/Ngày HĐ, Mã nhân viên / Mã KH / NCC, Mã chi phí/vụ việc/lợi nhuận.

### Nút chức năng (giao diện web)

**Thêm mới**, **Sao chép**, **Xóa**, **Lưu**, **Ghi sổ** (Rlsed), **Bỏ ghi sổ** (Unrelease), **Xem/Chọn** (mở danh sách hóa đơn AP để thanh toán), **In phiếu chi**, **Xuất Excel**, **Đóng**. Khi đã Ghi sổ, form bị khóa sửa.

> **Hệ thống tự kiểm tra khi Lưu:**
> - Kỳ không đóng; ngày chứng từ thuộc đúng kỳ; số chứng từ không trùng.
> - Bắt buộc tài khoản tiền, loại tiền, tỷ giá và ít nhất một dòng chi tiết hợp lệ.
> - Tài khoản trên dòng phải hợp lệ; số tiền không âm.

> **Lưu ý:** Chi tiền mặt hạch toán **Có TK 111**. Khi thanh toán hóa đơn AP đã chọn, số dư công nợ nhà cung cấp (331) giảm tương ứng sau khi ghi sổ. Chứng từ đã ghi sổ phải **Bỏ ghi sổ** trước khi sửa. Chi qua ngân hàng dùng màn **Phiếu chi ngân hàng**.
