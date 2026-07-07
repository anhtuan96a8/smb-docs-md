# Phân hệ Kiểm soát chất lượng (Quality Control — KCS)

Phân hệ Kiểm soát chất lượng quản lý việc kiểm tra chất lượng tại các điểm trong chuỗi cung ứng và sản xuất: kiểm tra đầu vào (IQC), kiểm tra trong quá trình sản xuất (PQC) và kiểm tra đầu ra (OQC). Kết quả kiểm tra gắn với phiếu nhập mua, lệnh sản xuất và thành phẩm, làm căn cứ chấp nhận/loại (NG) và theo dõi lỗi.

### Các loại kiểm tra

- **IQC (Input Quality Control):** kiểm tra chất lượng hàng mua khi nhập kho. Liên kết với phiếu nhập mua ở phân hệ Mua hàng.
- **PQC (Process Quality Control):** kiểm tra chất lượng trong quá trình sản xuất, theo công đoạn/lệnh sản xuất.
- **OQC (Output Quality Control):** kiểm tra chất lượng thành phẩm đầu ra trước khi nhập kho/giao hàng.

### Cấu trúc tài liệu phân hệ

- **Phân mục nhập liệu** — phiếu kiểm tra IQC, PQC, OQC.
- **Phân mục báo cáo** — kiểm tra IQC/OQC hằng ngày, tình trạng lỗi IQC, tổng hợp hàng chờ kiểm và hàng lỗi (NG).

### Đặc điểm

Mỗi phiếu kiểm tra ghi nhận kết quả **Đạt/Không đạt (NG)**, số lượng kiểm, số lượng lỗi và loại lỗi theo danh mục lỗi (QC Defect). Kết quả kiểm tra ảnh hưởng đến việc chấp nhận hàng vào kho hoặc chuyển tiếp công đoạn.

### Phím tắt dùng chung

- **F3**: mở danh sách chọn (mặt hàng, phiếu nguồn, loại lỗi...).
- Nút thao tác chuẩn: **Thêm mới**, **Lưu**, **Sao chép**, **Xóa**, **In**, **Đóng**.
