# Phân bổ chi phí trả trước (Calculate Allocation Expense)

**Nghiệp vụ áp dụng:** Cuối mỗi tháng, trích phân bổ các khoản chi phí trả trước (CCDC, bảo hiểm trả trước, tiền thuê trả trước...) vào chi phí trong kỳ. Hệ thống lấy các khoản đã khai báo, tính số phân bổ theo phương pháp đường thẳng (nguyên giá ÷ số tháng phân bổ), lưu chứng từ và ghi bút toán sang sổ cái.

<figure><img src="../../.gitbook/assets/fa-phan-bo-chi-phi.png" alt=""><figcaption></figcaption></figure>

### Các bước phân bổ

1. Vào **Menu → Kế toán → Tài sản cố định → Phân bổ chi phí trả trước**.
2. Nhấn **Thêm mới**. Hệ thống đặt **Kỳ** = tháng hiện tại, **Số chứng từ** tự sinh, **Diễn giải** tự điền.
3. Kiểm tra **Ngày chứng từ** và **Kỳ** cần phân bổ.
4. Hệ thống hiển thị **danh sách các khoản chi phí trả trước đủ điều kiện** phân bổ trong kỳ (giá trị, đã phân bổ lũy kế, phân bổ trong kỳ, còn lại).
5. **Tích chọn** các khoản cần phân bổ.
6. Nhấn **Lưu** — vừa lưu chứng từ phân bổ **vừa ghi sổ bút toán** vào sổ cái (không có bước Ghi sổ riêng).

- **Lưới các khoản phân bổ:** Mã, Tên khoản, Giá trị, Đã phân bổ lũy kế, **Phân bổ trong kỳ**, Còn lại, ô chọn.
- **Nút chức năng (web):** Thêm mới, **Lưu** (lưu + ghi sổ), Xuất Excel, Đóng.

> **Lưu ý:**
> - Bút toán phân bổ ghi **Nợ TK chi phí (627/641/642) / Có TK 242** theo khai báo của khoản chi phí.
> - Khoản khai báo ở **Danh mục chi phí phân bổ**; công cụ dụng cụ (CCDC) có thể có màn phân bổ riêng.
> - Chứng từ đã phân bổ được quản lý ở danh sách chứng từ phân bổ; muốn tính lại phải bỏ chứng từ của kỳ đó trước.
