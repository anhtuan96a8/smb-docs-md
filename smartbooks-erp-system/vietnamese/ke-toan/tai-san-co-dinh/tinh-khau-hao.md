# Tính khấu hao TSCĐ (Calculate Depreciation)

**Nghiệp vụ áp dụng:** Cuối mỗi tháng, trích khấu hao cho các tài sản cố định đang sử dụng. Hệ thống tự liệt kê tài sản đủ điều kiện khấu hao trong kỳ, tính số khấu hao theo phương pháp đường thẳng (dựa trên nguyên giá và số tháng khấu hao đã khai báo), lưu chứng từ khấu hao và ghi bút toán sang sổ cái.

<figure><img src="../../.gitbook/assets/fa-tinh-khau-hao.png" alt=""><figcaption></figcaption></figure>

### Các bước tính khấu hao

1. Vào **Menu → Kế toán → Tài sản cố định → Tính khấu hao TSCĐ**.
2. Nhấn **Thêm mới**. Hệ thống đặt **Kỳ** = tháng hiện tại, **Số chứng từ** tự sinh (tiền tố "KH"), và tự điền **Diễn giải** dạng "Khấu hao TSCĐ tháng/năm".
3. Kiểm tra **Ngày chứng từ** và **Kỳ** cần tính.
4. Hệ thống hiển thị **danh sách tài sản đủ điều kiện khấu hao** của kỳ (nguyên giá, khấu hao lũy kế, khấu hao trong tháng, giá trị còn lại).
5. **Tích chọn** các tài sản cần tính khấu hao (hoặc tích ô đầu cột để chọn tất cả).
6. Nhấn **Lưu**. Nút Lưu vừa lưu chứng từ khấu hao **vừa ghi sổ bút toán khấu hao** vào sổ cái (không có bước Ghi sổ riêng).

- **Thông tin chung:** Số chứng từ (tiền tố KH), Ngày chứng từ, Kỳ, Diễn giải (tự điền).
- **Lưới tài sản:** Mã tài sản, Tên, Nhóm, Nguyên giá, Khấu hao lũy kế, **Khấu hao trong tháng**, Giá trị còn lại, ô chọn.
- **Nút chức năng (web):** Thêm mới, **Lưu** (lưu + ghi sổ), Xuất Excel, Nhập dữ liệu (nếu áp dụng), Đóng.

> **Lưu ý:**
> - Bút toán khấu hao ghi **Nợ TK chi phí (627/641/642) / Có TK 214** theo tài khoản mặc định của nhóm TSCĐ.
> - Chứng từ khấu hao đã lưu (đã ghi sổ) được quản lý ở **Danh sách chứng từ khấu hao**; muốn tính lại phải bỏ chứng từ khấu hao của kỳ đó trước.
> - Chỉ tính khi tài sản đã khai báo đầy đủ nguyên giá và số tháng khấu hao; tài sản đã hết khấu hao hoặc đã thanh lý không còn trong danh sách.
