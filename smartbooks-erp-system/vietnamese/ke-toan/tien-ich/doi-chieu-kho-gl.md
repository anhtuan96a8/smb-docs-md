# Kiểm tra chi tiết Kho và GL (Check Inventory To GL)

**Nghiệp vụ áp dụng:** Đối chiếu chứng từ kho với sổ cái (GL) — kiểm tra phiếu kho đã đủ điều kiện lên GL chưa, đã có dòng GL tương ứng chưa, chênh lệch giữa số liệu kho (Sub) và GL là bao nhiêu, và có thiếu thiết lập tài khoản nào không. Giúp phát hiện chứng từ kho chưa/không lên đúng sổ cái trước khi lên báo cáo.

<figure><img src="../../.gitbook/assets/uf-doi-chieu-kho-gl.png" alt=""><figcaption></figcaption></figure>

Để kiểm tra chi tiết Kho và GL:

1. Vào **Menu → Kế toán → Tiện ích → Kiểm tra chi tiết Kho và GL**.
2. Chọn **Từ ngày / Đến ngày** cần kiểm tra.
3. Nhấn **Kiểm tra** để hệ thống nạp danh sách phiếu kho và so sánh với số liệu GL.
4. Xem các dòng: phiếu chưa lên GL, chênh lệch GL/Sub, thiếu setup tài khoản; lần về chứng từ tương ứng để xử lý.

- **Cột chính:** Số phiếu kho, Ngày, Tài khoản kho, Giá trị theo kho (Sub), Giá trị theo GL, Chênh lệch, tình trạng (đã lên GL / chưa / thiếu setup).
- **Các nút chức năng (web):** Kiểm tra, mở chứng từ gốc, Xuất Excel.

> **Lưu ý:** Chênh lệch kho – GL thường do chứng từ kho chưa ghi sổ, tính giá vốn chưa hoàn tất, hoặc hạch toán tay sai tài khoản kho. Xử lý hết chênh lệch trước khi khóa sổ.
