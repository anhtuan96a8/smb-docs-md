# Phiếu chi ngân hàng (Bank Payment)

**Nghiệp vụ áp dụng:** Ghi nhận các khoản chi qua tài khoản ngân hàng (TK 112): chuyển khoản thanh toán nhà cung cấp, phí ngân hàng, chuyển tiền. Thao tác giống Phiếu chi tiền mặt, khác ở tài khoản tiền là 112.

> **Ví dụ nghiệp vụ:** _(Dùng dữ liệu thật từ ảnh khi có ảnh.)_ Ví dụ minh họa: chuyển khoản thanh toán nhà cung cấp — Nợ TK 331 / Có TK 1121.

<figure><img src="../../.gitbook/assets/ca-phieu-chi-ngan-hang.png" alt=""><figcaption></figcaption></figure>

### Các bước nhập phiếu chi ngân hàng

1. Nhấn **Thêm mới**. **Ngày chứng từ** = hôm nay, **Kỳ** tự điền; Số chứng từ = `<NEW>`.
2. Chọn **Tài khoản ngân hàng** (TK 112) phù hợp (nếu doanh nghiệp có nhiều tài khoản).
3. Nhập **Người nhận tiền**, **Lý do chi VN/EN/KR**.
4. **Thanh toán công nợ:** nhấn **Xem/Chọn** để mở danh sách **hóa đơn phải trả (AP)** → chọn hóa đơn; hệ thống nạp các dòng thanh toán.
5. **Chi trực tiếp:** nhập các dòng chi tiết (tài khoản đối ứng, số tiền, thông tin hóa đơn/thuế nếu có).
6. Kiểm tra **Tổng tiền** rồi **Lưu** và **Ghi sổ (Rlsed)**.

- **Trường và lưới:** giống Phiếu chi tiền mặt (xem trang đó để biết chi tiết từng trường), chỉ khác **Tài khoản tiền là 112**.
- **Nút chức năng (web):** Thêm mới, Sao chép, Xóa, Lưu, **Ghi sổ**/**Bỏ ghi sổ**, **Xem/Chọn** (hóa đơn AP), In, Xuất Excel, Đóng.

> **Hệ thống tự kiểm tra khi Lưu:** như Phiếu chi tiền mặt (kỳ mở, tài khoản/loại tiền/tỷ giá bắt buộc, có dòng chi tiết hợp lệ).

> **Lưu ý:** Chi ngân hàng hạch toán **Có TK 112**. Chọn đúng tài khoản ngân hàng. Chứng từ đã ghi sổ phải Bỏ ghi sổ trước khi sửa.
