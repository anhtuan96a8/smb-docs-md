# Cấu hình giờ máy (Machine Hour Config)

**Nghiệp vụ áp dụng:** Khai báo số giờ máy chạy theo từng công đoạn trong kỳ, làm tiêu thức phân bổ chi phí sản xuất chung liên quan đến máy (khấu hao máy, điện, chi phí máy — nhóm 627...) vào giá thành sản phẩm khi tính giá thành. Màn cung cấp dữ liệu giờ máy đầu vào cho quá trình tính giá thành theo công đoạn.

<figure><img src="../../.gitbook/assets/ia-cau-hinh-gio-may.png" alt=""><figcaption></figcaption></figure>

Để cấu hình giờ máy:

1. Vào **Menu → Kế toán → Kế toán kho → Cấu hình giờ máy**.
2. Chọn **Kỳ** (tháng làm việc) ở ô chọn tháng; hệ thống tự lấy ngày đầu và ngày cuối tháng làm khoảng kỳ.
3. Nhấn **Tải** để nạp dữ liệu giờ máy đã lưu của kỳ, hoặc **Tải mới** để nạp lại danh sách công đoạn đang hoạt động (số giờ khởi tạo bằng 0).
4. Nhập **Giờ máy** cho từng công đoạn trên lưới; hoặc dùng **Copy từ giờ công** để lấy nhanh dữ liệu công đoạn từ Cấu hình giờ công; hoặc dùng **Phân bổ giờ máy** để chia một tổng giờ theo tiêu thức.
5. Nhấn **Lưu** để ghi dữ liệu giờ máy của kỳ.

### Giải thích các cột

- **Mã công đoạn:** Mã công đoạn sản xuất (nhấn **F3** để tra cứu). Là khóa của từng dòng trong kỳ.
- **Tên công đoạn:** Tên công đoạn, hệ thống tự hiển thị theo mã.
- **Giờ máy:** Số giờ máy chạy của công đoạn trong kỳ — trường nhập liệu chính, dùng làm tiêu thức phân bổ chi phí máy.
- **Nhóm công đoạn nguồn:** Nhóm/danh sách công đoạn nguồn dùng khi phân bổ giờ.
- **Phương pháp phân bổ giờ:** Cách chia giờ khi phân bổ (theo sản lượng tiêu chuẩn, theo sản lượng hoàn thành...).
- **Tổng giờ:** Tổng số giờ máy cần phân bổ cho nhóm công đoạn đã chọn.

### Các nút chức năng

- **Tải:** Nạp dữ liệu giờ máy đã lưu của kỳ đang chọn.
- **Tải mới:** Nạp lại danh sách công đoạn đang hoạt động, giờ khởi tạo bằng 0.
- **Tính lại:** Tính lại số giờ máy theo dữ liệu sản lượng hiện tại khi số liệu nguồn thay đổi.
- **Copy từ giờ công:** Đồng bộ/sao chép nhanh danh sách công đoạn và cơ cấu giờ từ Cấu hình giờ công sang màn giờ máy để không phải nhập lại từ đầu.
- **Phân bổ giờ máy:** Mở hộp thoại chọn nhóm công đoạn nguồn, phương pháp phân bổ và tổng giờ, rồi chia tự động về các công đoạn.
- **Lưu:** Ghi số giờ máy của kỳ.
- **Xóa:** Xóa các dòng đang chọn trên lưới.
- **Xuất dữ liệu (Excel):** Kết xuất dữ liệu giờ máy ra tệp Excel.
- **Import tệp:** Nạp dữ liệu giờ máy từ tệp Excel theo mẫu (tải file mẫu trước khi nhập).

> **Lưu ý:** Số giờ máy thường được **nhập tay** hoặc phân bổ theo kỳ (tổng hợp từ nhật ký vận hành máy/sản lượng thực tế). Nếu công đoạn thiếu giờ máy, tỷ lệ phân bổ chi phí máy về giá thành có thể bằng 0. Phân biệt với **Cấu hình giờ công**: giờ công là tiêu thức cho chi phí nhân công, giờ máy là tiêu thức cho chi phí liên quan đến máy.

> **Liên kết:** Giờ máy là tiêu thức phân bổ chi phí khi chạy **Tính giá tồn kho / tính giá thành theo công đoạn**. Khi sửa giờ máy sau khi đã chạy tính giá thành, cần chạy lại bước tính giá để số liệu cập nhật theo.
