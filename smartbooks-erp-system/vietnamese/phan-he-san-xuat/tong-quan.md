# Phân hệ Sản xuất (Manufacturing)

Phân hệ Sản xuất quản lý quy trình sản xuất từ định mức nguyên vật liệu (BOM), lệnh sản xuất (MO), xuất nguyên vật liệu, nhập kho thành phẩm đến theo dõi dở dang (WIP) và quản lý lô. Phân hệ liên kết chặt với Quản lý kho (xuất NVL, nhập thành phẩm) và với tính giá vốn sản xuất.

### Quy trình nghiệp vụ tổng thể

1. **Định mức nguyên vật liệu (BOM)** — khai báo thành phần NVL và tỷ lệ để sản xuất một thành phẩm.
2. **Lệnh sản xuất (MO)** — tạo lệnh sản xuất cho thành phẩm với số lượng, thời gian; lấy định mức từ BOM.
3. **Xuất NVL cho lệnh sản xuất (S1)** — xuất nguyên vật liệu từ kho cho MO, ghi giảm tồn NVL.
4. **Nhập kho thành phẩm từ MO (R2)** — nhập thành phẩm hoàn thành vào kho, ghi tăng tồn thành phẩm.
5. **Sinh lô / đóng gói (Gen Lot Packing)** và **tháo lệnh (MO Unpack)** — quản lý lô và điều chỉnh khi cần.
6. **Kiểm soát chất lượng trong sản xuất (QC MO)** — gắn kiểm tra chất lượng vào lệnh sản xuất.

### Cấu trúc tài liệu phân hệ

- **Phân mục nhập liệu** — BOM, lệnh sản xuất, xuất NVL cho MO, nhập kho thành phẩm, sinh lô/đóng gói, QC theo MO, tháo lệnh.
- **Phân mục xử lý** — kế hoạch sản xuất (Production Planning).
- **Phân mục báo cáo** — tình trạng và tổng hợp lệnh sản xuất, kế hoạch, theo dõi sản xuất hằng ngày, quản lý lô, đánh giá dở dang (WIP).

### Trạng thái và đặc điểm

Chứng từ sản xuất vận hành theo trạng thái Open / Processing / Completed / Cancelled. Chênh lệch giữa NVL thực tế xuất và định mức kế hoạch được theo dõi để phục vụ phân tích và tính giá vốn. Việc nhập thành phẩm và xuất NVL đồng thời cập nhật tồn kho ở phân hệ Quản lý kho.

### Phím tắt dùng chung

- **F3**: mở danh sách chọn (thành phẩm, NVL, kho, công đoạn...).
- Nút thao tác chuẩn: **Thêm mới**, **Lưu**, **Sao chép**, **Xóa**, **In**, **Đóng**.
