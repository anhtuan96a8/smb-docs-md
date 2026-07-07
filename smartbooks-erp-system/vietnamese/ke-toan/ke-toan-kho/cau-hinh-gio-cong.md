# Cấu hình giờ công (Working Hour Config)

**Nghiệp vụ áp dụng:** Khai báo số giờ công (nhân công) theo từng công đoạn trong kỳ, làm tiêu thức phân bổ chi phí nhân công/chi phí sản xuất chung (nhóm 627...) vào giá thành sản phẩm khi tính giá thành. Màn cung cấp dữ liệu giờ công đầu vào cho quá trình tính giá thành theo công đoạn.

<figure><img src="../../.gitbook/assets/ia-cau-hinh-gio-cong.png" alt=""><figcaption></figcaption></figure>

Để cấu hình giờ công:

1. Vào **Menu → Kế toán → Kế toán kho → Cấu hình giờ công**.
2. Chọn **Kỳ** (tháng làm việc) ở ô chọn tháng; hệ thống tự lấy ngày đầu và ngày cuối tháng làm khoảng kỳ.
3. Nhấn **Tải** để nạp dữ liệu giờ công đã lưu của kỳ, hoặc **Tải mới** để nạp lại danh sách công đoạn đang hoạt động (số giờ khởi tạo bằng 0) khi kỳ chưa có dữ liệu.
4. Nhập **Giờ làm việc** cho từng công đoạn trực tiếp trên lưới; hoặc dùng **Phân bổ giờ công** để chia một tổng giờ theo tiêu thức.
5. Nhấn **Lưu** để ghi dữ liệu giờ công của kỳ.

### Giải thích các cột

- **Mã công đoạn:** Mã công đoạn sản xuất (nhấn **F3** tại ô để tra cứu công đoạn). Là khóa của từng dòng trong kỳ.
- **Tên công đoạn:** Tên công đoạn, hệ thống tự hiển thị theo mã.
- **Giờ làm việc (giờ công):** Số giờ công của công đoạn trong kỳ — trường nhập liệu chính, dùng làm tiêu thức phân bổ.
- **Nhóm công đoạn nguồn:** Nhóm/danh sách công đoạn nguồn dùng khi phân bổ giờ.
- **Phương pháp phân bổ giờ:** Cách chia giờ khi phân bổ (ví dụ theo sản lượng tiêu chuẩn, theo sản lượng hoàn thành).
- **Tổng giờ:** Tổng số giờ cần phân bổ cho nhóm công đoạn đã chọn.

### Các nút chức năng

- **Tải:** Nạp dữ liệu giờ công đã lưu của kỳ đang chọn.
- **Tải mới:** Nạp lại danh sách công đoạn đang hoạt động, giờ khởi tạo bằng 0 (dùng cho kỳ mới).
- **Tính lại:** Tính lại số giờ theo dữ liệu sản lượng hiện tại khi số liệu nguồn thay đổi.
- **Phân bổ giờ công:** Mở hộp thoại chọn nhóm công đoạn nguồn, phương pháp phân bổ và tổng giờ, rồi chia tự động về các công đoạn trên lưới.
- **Lưu:** Ghi số giờ công của kỳ.
- **Xóa:** Xóa các dòng đang chọn trên lưới.
- **Xuất dữ liệu (Excel):** Kết xuất dữ liệu giờ công ra tệp Excel.
- **Import tệp:** Nạp dữ liệu giờ công từ tệp Excel theo mẫu (nhấn nút mẫu để tải file mẫu trước).

> **Lưu ý:** Số giờ công thường được **nhập tay** hoặc phân bổ theo kỳ (tổng hợp từ số liệu chấm công/sản lượng thực tế của bộ phận sản xuất). Nếu công đoạn thiếu giờ công, tỷ lệ phân bổ chi phí về giá thành có thể bằng 0.

> **Liên kết:** Giờ công là tiêu thức phân bổ chi phí khi chạy **Tính giá tồn kho / tính giá thành theo công đoạn**. Khi sửa giờ công sau khi đã chạy tính giá thành, cần chạy lại bước tính giá để số liệu giá thành cập nhật theo.
