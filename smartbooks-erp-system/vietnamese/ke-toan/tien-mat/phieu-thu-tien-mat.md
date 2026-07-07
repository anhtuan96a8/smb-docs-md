# Phiếu thu tiền mặt (Cash Receipt)

**Nghiệp vụ áp dụng:** Ghi nhận các khoản tiền mặt nhận được (TK 111): thu tiền bán hàng, thu hồi công nợ khách hàng, thu hồi tạm ứng, thu khác. Có thể chọn hóa đơn phải thu (AR) để tự nạp nội dung thu.

> **Ví dụ nghiệp vụ:** _(Dùng dữ liệu thật từ ảnh khi có ảnh.)_ Ví dụ minh họa: thu tiền mặt khách hàng trả nợ — Nợ TK 1111 / Có TK 131.

<figure><img src="../../.gitbook/assets/ca-phieu-thu-tien-mat.png" alt=""><figcaption></figcaption></figure>

### Các bước nhập phiếu thu

1. Nhấn **Thêm mới**. Hệ thống đặt **Ngày chứng từ** = hôm nay, **Kỳ** = MMyyyy, **Loại tiền** = VND, **Tỷ giá** = 1, tự lấy **Tài khoản tiền** mặc định (TK 111). Số chứng từ = `<NEW>`.
2. Kiểm tra **Ngày chứng từ**, **Kỳ**, **Tài khoản tiền** (111).
3. Nhập **Người nộp tiền**, **Lý do thu VN/EN/KR**.
4. **Nếu thu tất toán công nợ khách hàng:** nhấn **Xem/Chọn** để mở danh sách **hóa đơn phải thu (AR)** theo khoảng ngày → chọn hóa đơn cần thu. Hệ thống nạp các dòng và loại tiền/tỷ giá từ hóa đơn AR.
5. **Nếu thu trực tiếp:** nhập từng dòng chi tiết — **Tài khoản đối ứng** (doanh thu/công nợ), **Số tiền**, thông tin hóa đơn nếu có, **Mã KH/nhân viên**.
6. Kiểm tra **Tổng tiền** rồi nhấn **Lưu**, sau đó **Ghi sổ (Rlsed)**.

### Giải thích các trường

- **Thông tin chung (Header):** Số chứng từ, Ngày/Kỳ, Người nộp tiền, Tài khoản tiền (111)/Loại tiền/Tỷ giá, Chứng từ phải thu liên kết (khi thu công nợ), Lý do thu VN/EN/KR.
- **Lưới chi tiết:** Tài khoản đối ứng, Diễn giải dòng, Số tiền, Số HĐ/Sêri/Ngày HĐ (nếu có), Mã KH / nhân viên, Mã chi phí/vụ việc/lợi nhuận.

### Nút chức năng (giao diện web)

**Thêm mới**, **Sao chép**, **Xóa**, **Lưu**, **Ghi sổ** (Rlsed), **Bỏ ghi sổ** (Unrelease), **Xem/Chọn** (mở danh sách hóa đơn AR để thu), **In phiếu thu**, **Xuất Excel**, **Đóng**.

> **Hệ thống tự kiểm tra khi Lưu:** kỳ không đóng; tài khoản tiền/loại tiền/tỷ giá bắt buộc; có ít nhất một dòng chi tiết hợp lệ; số tiền không âm.

> **Lưu ý:** Thu tiền mặt hạch toán **Nợ TK 111**. Khi thu theo hóa đơn AR đã chọn, số dư phải thu (131) giảm tương ứng sau khi ghi sổ. Thu qua ngân hàng dùng màn **Phiếu thu ngân hàng**.
