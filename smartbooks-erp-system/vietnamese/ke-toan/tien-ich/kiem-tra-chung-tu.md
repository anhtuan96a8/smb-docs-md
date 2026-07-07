# Kiểm tra chứng từ (Kiểm tra cân đối phát sinh)

**Nghiệp vụ áp dụng:** Kiểm tra các chứng từ đã lên sổ cái (GL) bị hạch toán không cân — số tiền bên Nợ không bằng bên Có, thiếu tài khoản, hoặc lệch loại tiền. Giúp phát hiện sai sót trước khi lên báo cáo/khóa sổ. Đây là màn chỉ xem, không sửa trực tiếp.

<figure><img src="../../.gitbook/assets/uf-kiem-tra-chung-tu.png" alt=""><figcaption></figcaption></figure>

### Các bước kiểm tra

1. Vào **Menu → Kế toán → Tiện ích → Kiểm tra cân đối phát sinh**.
2. Nhấn **Kiểm tra**. Hệ thống rà toàn bộ chứng từ GL và liệt kê các chứng từ có vấn đề. Khi xong, hiển thị thông báo hoàn tất.
3. Xem danh sách kết quả; dùng ô lọc/sắp xếp trên từng cột để khoanh vùng.
4. Mở chứng từ tương ứng ở phân hệ nguồn để điều chỉnh.

- **Cột chính:** Số chứng từ, Phân hệ (Module), Loại lệch (Nợ≠Có / thiếu tài khoản / lệch loại tiền), Chênh lệch.
- **Các nút chức năng (web):** **Kiểm tra**, lọc/sắp xếp theo cột, phân trang.

> **Lưu ý:** Màn này chỉ phát hiện và liệt kê; việc sửa thực hiện tại chứng từ gốc ở phân hệ tương ứng. Nên chạy kiểm tra định kỳ và trước khi khóa sổ.
