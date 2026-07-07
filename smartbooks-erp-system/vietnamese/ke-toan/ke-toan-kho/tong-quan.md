# Kế toán kho & Giá thành (Inventory Accounting — IA)

Nhóm Kế toán kho & Giá thành xử lý phần kế toán của tồn kho và tính giá thành sản xuất: duyệt/chốt số liệu tồn kho cho kế toán, cấu hình tiêu thức phân bổ (giờ công, giờ máy), chạy tính giá tồn kho/giá thành, và các báo cáo giá vốn, giá thành, dở dang (WIP). Đây là cầu nối giữa phân hệ Kho, Sản xuất và Sổ cái (GL).

### Cấu trúc

- **Duyệt/chốt số liệu:** Duyệt tồn kho kế toán.
- **Cấu hình giá thành:** Cấu hình giờ công, Cấu hình giờ máy.
- **Xử lý:** Tính giá tồn kho / giá thành (Inventory Process).
- **Báo cáo:** Tình hình tồn kho (giá vốn), Biến động nhập xuất tồn (giá vốn), Chi tiết mặt hàng, Bảng tính giá thành, Giá thành sản phẩm, Đánh giá dở dang (WIP), Chi tiết/Tổng hợp giá vốn – doanh thu, Chi tiết bán/mua... (xem trang Báo cáo).

### Vai trò

- Sau khi phân hệ Kho ghi nhận nhập/xuất và phân hệ Sản xuất ghi nhận sản xuất, nhóm này **tính giá vốn/giá thành** cho kỳ và chốt số liệu để lên báo cáo tài chính.
- Kết quả tính giá được dùng cho báo cáo giá vốn (Cost of Goods Sold), giá thành và đối chiếu kho – GL.

> **Lưu ý:** Nghiệp vụ tính giá thành phụ thuộc phương pháp và cấu hình riêng của từng doanh nghiệp. Nội dung dưới đây mô tả khung chung; các bước chi tiết cần xác nhận theo quy trình thực tế. Ảnh minh họa chờ cung cấp.

> **Phương pháp tính giá:** Hệ thống tính **giá thành theo phân bước (công đoạn)**, áp giá xuất/tồn theo **bình quân tháng** hoặc **bình quân liên hoàn**; chi phí sản xuất phân bổ xuống sản phẩm theo tiêu thức: sản lượng hoàn thành, chi phí NVL (621), giờ công, giờ máy, định mức (BOM) hoặc số lượng chuẩn. Chi tiết xem trang **Tính giá tồn kho / giá thành**.
