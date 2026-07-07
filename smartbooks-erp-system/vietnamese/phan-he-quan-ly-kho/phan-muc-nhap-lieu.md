# Phân mục nhập liệu — Phân hệ Quản lý kho

Phân mục này hướng dẫn tạo và chỉnh sửa các chứng từ làm thay đổi tồn kho: Yêu cầu xuất/chuyển kho, Chuyển kho, Kiểm kho, Điều chỉnh kho, Nhập khác và Xuất khác.

---

### Yêu cầu xuất/chuyển kho (Inventory Request — IR)

**Phạm vi áp dụng:** Bộ phận có nhu cầu lập yêu cầu xuất hoặc chuyển vật tư/hàng hóa. Phiếu IR sau khi duyệt là căn cứ để chuyển kho hoặc xuất dùng.

> **Ví dụ nghiệp vụ:** Yêu cầu IR26/050030 ngày 11/05/2026 — xuất NVL001 số lượng 500 kg từ kho tổng sang kho sản xuất.

<figure><img src="../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

Vào **Menu → Quản lý kho → Yêu cầu xuất/chuyển kho**. Các bước: nhấn **Thêm mới**, chọn **Ngày**, **Kho xuất / Kho nhận**, nhập từng dòng **Mặt hàng** (F3) và **Số lượng**, rồi **Lưu** và trình duyệt ở phân mục xử lý.

> **Lưu ý:** IR đã duyệt mới tạo được phiếu chuyển kho tương ứng.

---

### Chuyển kho (Stock Transfer — TS)

**Phạm vi áp dụng:** Chuyển hàng giữa các kho trong nội bộ, có quản lý lô và vị trí. Chứng từ này ghi giảm tồn ở kho đi và chờ xác nhận để ghi tăng tồn ở kho đến.

> **Ví dụ nghiệp vụ:** Phiếu TS26/050012 ngày 12/05/2026 — chuyển NVL001 số lượng 500 kg từ kho tổng (WH01) sang kho sản xuất (WH02).

<figure><img src="../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

Vào **Menu → Quản lý kho → Chuyển kho**. Các bước:

1. Nhấn **Thêm mới**; số phiếu tự sinh khi lưu.
2. Chọn **Ngày**, **Kho xuất**, **Kho nhận**. Có thể tạo từ nguồn (yêu cầu IR / nhập sản xuất R2 / xuất S4).
3. Nhập từng dòng: **Mặt hàng** (F3), **Số lượng**, **Lô (lot)** và vị trí nếu có quản lý lô.
4. Nhấn **Lưu**. Sau đó thực hiện **Xác nhận chuyển kho** ở kho đến (phân mục xử lý) để hoàn tất ghi tăng tồn.

- **Nút chức năng:** Thêm mới / Lưu / Sao chép / Xóa; Gửi/Xác nhận; In phiếu; Tải mẫu / Nhập từ Excel.

> **Lưu ý:** Với hàng quản lý lô, phải chọn đúng lô và tuân theo nguyên tắc xuất kho (ví dụ FIFO) theo cấu hình. Tồn ở kho đến chỉ tăng sau khi được xác nhận.

---

### Kiểm kho (Stock Check — MFSC)

**Phạm vi áp dụng:** Kiểm kê tồn kho thực tế so với sổ sách tại một thời điểm. Sau khi duyệt, phần chênh lệch được hệ thống tự sinh phiếu điều chỉnh (AJ).

> **Ví dụ nghiệp vụ:** Phiếu kiểm kho MFSC26/050004 cuối tháng 05/2026 tại kho WH01 — hệ thống nạp tồn sổ theo từng mặt hàng/lô để nhập số đếm thực tế.

<figure><img src="../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

Vào **Menu → Quản lý kho → Kiểm kho**. Các bước:

1. Nhấn **Thêm mới**, chọn **Kho** và **Nhóm mặt hàng (class)** cần kiểm; hệ thống nạp danh sách mặt hàng/lô kèm tồn sổ.
2. Nhập **Số lượng thực tế** đếm được cho từng dòng (hoặc nhập từ Excel).
3. Nhấn **Lưu**, rồi **Gửi duyệt**.
4. Người duyệt **Duyệt** phiếu; hệ thống tự sinh phiếu điều chỉnh (AJ) cho phần chênh lệch giữa thực tế và sổ.

- **Nút chức năng:** Thêm mới / Lưu / Sao chép; Nhập từ Excel; Gửi duyệt / Duyệt / Từ chối / Hủy; Bỏ ghi (revert).

> **Lưu ý:** Chênh lệch thừa/thiếu sau kiểm kê được xử lý qua phiếu điều chỉnh tự sinh; không sửa tồn trực tiếp.

---

### Điều chỉnh kho (Stock Adjustment — AJ)

**Phạm vi áp dụng:** Điều chỉnh tăng/giảm tồn kho theo kết quả kiểm kê hoặc lý do khác (hao hụt, sai lệch). Có thể do kiểm kho sinh tự động hoặc lập thủ công.

Lập phiếu điều chỉnh, chọn **Kho**, từng dòng **Mặt hàng**, **Lô**, **Số lượng điều chỉnh (+/−)** và lý do, sau đó lưu và ghi sổ.

> **Lưu ý:** Phiếu điều chỉnh ảnh hưởng trực tiếp tồn kho và giá vốn; cần kiểm tra kỹ trước khi ghi sổ.

---

### Nhập khác (Other Stock Receipt)

**Phạm vi áp dụng:** Nhập kho không thuộc mua hàng/sản xuất (ví dụ nhập biếu tặng, nhập lại tài sản, nhập thừa). Ghi tăng tồn kho theo mặt hàng.

<figure><img src="../.gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

Lập phiếu, chọn **Kho nhập**, từng dòng **Mặt hàng**, **Số lượng**, **Đơn giá** (nếu cần cho giá vốn) và lý do, rồi lưu.

---

### Xuất khác (Other Stock Issue)

**Phạm vi áp dụng:** Xuất kho không thuộc bán hàng/sản xuất (ví dụ xuất dùng nội bộ, xuất hủy, xuất biếu tặng). Ghi giảm tồn kho theo mặt hàng.

Lập phiếu, chọn **Kho xuất**, từng dòng **Mặt hàng**, **Lô**, **Số lượng** và lý do, rồi lưu.

> **Lưu ý:** Các phiếu nhập khác/xuất khác cần được ghi sổ ở phân mục xử lý để cập nhật chính thức vào tồn kho.
