# Thanh lý TSCĐ / CCDC (Fixed Asset Disposal)

**Nghiệp vụ áp dụng:** Ghi nhận thanh lý, nhượng bán hoặc loại bỏ tài sản cố định (hoặc công cụ dụng cụ) khỏi sổ sách do hết thời gian sử dụng, hư hỏng hoặc không còn nhu cầu. Hệ thống tự tính giá trị còn lại, ghi giảm nguyên giá/hao mòn và xác định lãi/lỗ thanh lý; nếu có nhượng bán, có thể đồng thời sinh hóa đơn phải thu (AR).

<figure><img src="../../.gitbook/assets/fa-thanh-ly-tai-san.png" alt=""><figcaption></figcaption></figure>

### Các bước thanh lý

1. Vào **Menu → Kế toán → Tài sản cố định → Thanh lý TSCĐ**. Nhấn **Thêm mới**.
2. Chọn **loại thanh lý:** tài sản cố định hoặc công cụ dụng cụ/chi phí phân bổ.
3. Nhập **Ngày chứng từ**, **Kỳ** (thuộc kỳ đang mở).
4. Chọn **Tài sản** cần thanh lý (F3). Hệ thống hiển thị **nguyên giá**, **hao mòn lũy kế** và **giá trị còn lại** tại thời điểm thanh lý.
5. Nếu **nhượng bán**: nhập **giá bán**, **thuế** và chọn tùy chọn **tạo hóa đơn phải thu (AR)** để hệ thống sinh chứng từ phải thu tương ứng khi ghi sổ.
6. Kiểm tra **lãi/lỗ thanh lý** hệ thống xác định.
7. Nhấn **Lưu**, rồi **Ghi sổ (Rlsed)** để đưa bút toán thanh lý sang sổ cái.

### Giải thích các trường

- **Thông tin chung:** Số chứng từ, Ngày, Kỳ, loại thanh lý (tài sản/CCDC).
- **Lưới tài sản thanh lý:** Mã/Tên tài sản, Nguyên giá, Hao mòn lũy kế, Giá trị còn lại, Giá bán (nếu nhượng bán), Thuế, Lãi/lỗ.
- **Tùy chọn:** Tạo hóa đơn phải thu (AR) khi nhượng bán.

### Nút chức năng (giao diện web)

**Thêm mới**, **Lưu**, **Ghi sổ** (Rlsed), **Bỏ ghi sổ** (Unrelease), **Xóa**, **In**, **Đóng**. Chứng từ đã ghi sổ được quản lý ở **Danh sách chứng từ thanh lý**.

> **Lưu ý:**
> - Bút toán thanh lý: ghi **giảm nguyên giá (Có TK 211/213)**, **giảm hao mòn (Nợ TK 214)**, phần giá trị còn lại đưa vào chi phí, và ghi nhận **lãi/lỗ thanh lý (TK 711/811)**.
> - Nếu bật **Tạo hóa đơn phải thu**, khi ghi sổ hệ thống sinh chứng từ AR cho khoản nhượng bán.
> - Sau khi thanh lý và ghi sổ, tài sản **ngừng trích khấu hao**. Muốn điều chỉnh phải Bỏ ghi sổ trước.
