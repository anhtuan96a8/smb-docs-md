# Phiếu thu ngân hàng (Bank Receipt)

**Nghiệp vụ áp dụng:** Ghi nhận các khoản tiền nhận qua tài khoản ngân hàng (TK 112): khách hàng chuyển khoản, thu lãi ngân hàng, nhận tiền vay. Thao tác giống Phiếu thu tiền mặt, khác ở tài khoản tiền là 112.

> **Ví dụ nghiệp vụ:** _(Dùng dữ liệu thật từ ảnh khi có ảnh.)_ Ví dụ minh họa: khách hàng chuyển khoản trả nợ — Nợ TK 1121 / Có TK 131.

<figure><img src="../../.gitbook/assets/ca-phieu-thu-ngan-hang.png" alt=""><figcaption></figcaption></figure>

### Các bước nhập phiếu thu ngân hàng

1. Nhấn **Thêm mới**. **Ngày chứng từ** = hôm nay, **Kỳ** tự điền; Số chứng từ = `<NEW>`.
2. Chọn **Tài khoản ngân hàng** (TK 112) phù hợp.
3. Nhập **Người nộp tiền**, **Lý do thu VN/EN/KR**.
4. **Thu tất toán công nợ:** nhấn **Xem/Chọn** để mở danh sách **hóa đơn phải thu (AR)** → chọn hóa đơn; hệ thống nạp các dòng thu.
5. **Thu trực tiếp:** nhập các dòng chi tiết (tài khoản đối ứng, số tiền).
6. Kiểm tra **Tổng tiền** rồi **Lưu** và **Ghi sổ (Rlsed)**.

- **Trường và lưới:** giống Phiếu thu tiền mặt (xem trang đó để biết chi tiết), chỉ khác **Tài khoản tiền là 112**.
- **Nút chức năng (web):** Thêm mới, Sao chép, Xóa, Lưu, **Ghi sổ**/**Bỏ ghi sổ**, **Xem/Chọn** (hóa đơn AR), In, Xuất Excel, Đóng.

> **Hệ thống tự kiểm tra khi Lưu:** như Phiếu thu tiền mặt.

> **Lưu ý:** Thu ngân hàng hạch toán **Nợ TK 112**. Chọn đúng tài khoản ngân hàng. Chứng từ đã ghi sổ phải Bỏ ghi sổ trước khi sửa.
