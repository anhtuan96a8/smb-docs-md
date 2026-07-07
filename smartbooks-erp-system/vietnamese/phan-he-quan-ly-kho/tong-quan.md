# Phân hệ Quản lý kho (Inventory Management)

Phân hệ Quản lý kho theo dõi mọi biến động và số dư tồn kho: yêu cầu xuất/chuyển kho, chuyển kho, kiểm kho, điều chỉnh kho, nhập/xuất khác. Đây là nơi tập trung các chứng từ làm thay đổi tồn kho từ các phân hệ Bán hàng, Mua hàng và Sản xuất, đồng thời là cơ sở cho tính giá vốn và các báo cáo tồn kho.

### Nhóm chứng từ và luồng nghiệp vụ

- **Yêu cầu xuất/chuyển kho (IR)** — bộ phận có nhu cầu lập yêu cầu; sau khi duyệt là căn cứ chuyển kho hoặc xuất dùng.
- **Chuyển kho (TS)** — chuyển hàng giữa các kho, có quản lý lô (lot) và vị trí; cần bước xác nhận nhận hàng ở kho đến.
- **Kiểm kho (Stock Check)** — kiểm kê thực tế so với sổ; sau khi duyệt tự sinh phiếu điều chỉnh (AJ) cho phần chênh lệch.
- **Điều chỉnh kho (Stock Adjustment — AJ)** — điều chỉnh tăng/giảm tồn kho theo kết quả kiểm kê hoặc lý do khác.
- **Nhập khác / Xuất khác** — nhập/xuất kho không thuộc mua/bán/sản xuất (ví dụ nhập biếu tặng, xuất hủy).

### Cấu trúc tài liệu phân hệ

- **Phân mục nhập liệu** — yêu cầu xuất/chuyển kho, chuyển kho, kiểm kho, điều chỉnh kho, nhập khác, xuất khác.
- **Phân mục xử lý** — ghi sổ/khóa kỳ (Post Transactions), duyệt yêu cầu, duyệt kiểm kho, xác nhận chuyển kho, báo cáo toàn bộ phát sinh.
- **Phân mục báo cáo** — tồn kho, biến động nhập xuất tồn, báo cáo nhập/xuất, thẻ kho, kiểm kê, tồn an toàn.

### Trạng thái và đặc điểm

Các chứng từ kho vận hành theo trạng thái Open / Processing / Completed / Cancelled và cần **ghi sổ (post)** để cập nhật chính thức vào tồn kho và giá vốn. Nhiều chứng từ có **quản lý lô (lot) và vị trí**, và tuân theo nguyên tắc xuất kho (ví dụ FIFO) tùy cấu hình.

### Phím tắt dùng chung

- **F3**: mở danh sách chọn (mặt hàng, kho, nhóm mặt hàng...).
- Nút thao tác chuẩn: **Thêm mới**, **Lưu**, **Sao chép**, **Xóa**, **In**, **Đóng**.
