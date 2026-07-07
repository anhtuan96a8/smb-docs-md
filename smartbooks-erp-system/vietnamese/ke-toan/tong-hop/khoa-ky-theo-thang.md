# Khóa kỳ theo tháng (Closing Data By Month)

**Nghiệp vụ áp dụng:** Khóa kỳ kế toán theo tháng để chốt số liệu, chặn nhập/sửa/ghi sổ chứng từ trong kỳ đã khóa. Thực hiện sau khi hoàn tất kiểm tra và ghi sổ toàn bộ chứng từ của kỳ.

<figure><img src="../../.gitbook/assets/gl-khoa-ky-theo-thang.png" alt=""><figcaption></figcaption></figure>

Để khóa kỳ:

1. Vào **Menu → Kế toán → Khóa kỳ theo tháng**.
2. Nhập **Kỳ kế toán** cần khóa theo định dạng tháng-năm (ví dụ `01-2026`).
3. Nhấn **Lưu** để thêm lệnh khóa. Hệ thống rà chứng từ chưa ghi sổ trước khi cho khóa.
4. Muốn mở lại kỳ đã khóa: chọn dòng kỳ đó và nhấn **Xóa** (xóa lệnh khóa).

- **Các nút chức năng (giao diện web):**
  - **Lưu:** ghi nhận kỳ đã khóa.
  - **Xóa:** mở lại kỳ/năm đã khóa khi cần điều chỉnh (cần quyền xóa).
  - **Đóng:** thoát màn hình.

> **Hệ thống tự kiểm tra khi khóa:** Trước khi khóa, hệ thống kiểm tra các chứng từ chưa ghi sổ ở các phân hệ liên quan (Phải trả, Phải thu, Tiền mặt, Kho). Nếu còn chứng từ chưa ghi sổ, hệ thống báo cần ghi sổ hết trước khi khóa kỳ. Khi khóa kỳ, các bút toán kế toán tổng hợp của kỳ đồng thời được chuyển sang trạng thái Đã ghi sổ.

> **Lưu ý:** Kỳ đã khóa chặn mọi thao tác nhập/sửa/ghi sổ trong kỳ đó. Muốn điều chỉnh chứng từ trong kỳ đã khóa phải mở lại kỳ trước.
