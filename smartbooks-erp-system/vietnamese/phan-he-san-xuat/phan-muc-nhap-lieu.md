# Phân mục nhập liệu — Phân hệ Sản xuất

Phân mục này hướng dẫn tạo và chỉnh sửa các chứng từ của quy trình sản xuất: Định mức (BOM), Lệnh sản xuất, Xuất NVL cho MO, Nhập kho thành phẩm, Sinh lô/đóng gói, QC theo MO và Tháo lệnh.

---

### Định mức nguyên vật liệu (BOM List)

**Phạm vi áp dụng:** Khai báo thành phần nguyên vật liệu và định mức để sản xuất một thành phẩm. BOM là cơ sở để lệnh sản xuất tính nhu cầu NVL và để tính giá vốn.

> **Ví dụ nghiệp vụ:** BOM cho thành phẩm TP001 — 1 sản phẩm cần 0,5 kg NVL001 và 2 cái NVL002; có thể có nhiều phiên bản (version) theo thời gian áp dụng.

<figure><img src="../.gitbook/assets/image (90).png" alt=""><figcaption></figcaption></figure>

Vào **Menu → Sản xuất → Định mức (BOM)**. Các bước:

1. Nhấn **Thêm mới**, chọn **Thành phẩm** (F3) và **Phiên bản / ngày áp dụng**.
2. Nhập từng dòng NVL: **Mặt hàng NVL** (F3), **Đơn vị tính**, **Định mức (số lượng cho 1 đơn vị thành phẩm)**, tỷ lệ hao hụt nếu có.
3. Nhấn **Lưu**.

- **Nút chức năng:** Thêm mới / Lưu / Sao chép / Xóa; quản lý phiên bản BOM; In; Nhập từ Excel.

> **Lưu ý:** Khi tạo lệnh sản xuất, hệ thống lấy đúng phiên bản BOM còn hiệu lực để tính nhu cầu NVL.

---

### Lệnh sản xuất (Manufacturing Order — MO)

**Phạm vi áp dụng:** Tạo lệnh sản xuất cho thành phẩm với số lượng và thời gian; hệ thống lấy định mức từ BOM để xác định nhu cầu NVL. MO là trung tâm điều phối xuất NVL và nhập thành phẩm.

> **Ví dụ nghiệp vụ:** Lệnh MO26/050003 ngày 12/05/2026 — sản xuất TP001 số lượng 1.000 sản phẩm, dự kiến hoàn thành 20/05/2026.

<figure><img src="../.gitbook/assets/image (96).png" alt=""><figcaption></figcaption></figure>

Vào **Menu → Sản xuất → Lệnh sản xuất**. Các bước:

1. Nhấn **Thêm mới**; số MO tự sinh khi lưu.
2. Chọn **Thành phẩm** (F3), nhập **Số lượng cần sản xuất**, **Ngày bắt đầu / hoàn thành dự kiến**, kho nhập thành phẩm.
3. Hệ thống nạp nhu cầu NVL theo BOM; kiểm tra và điều chỉnh nếu cần.
4. Nhấn **Lưu**.

- **Nút chức năng:** Thêm mới / Lưu / Sao chép / Xóa; Hoàn thành; In lệnh; theo dõi tiến độ.

> **Lưu ý:** Số lượng NVL cần dùng được tính theo định mức BOM × số lượng sản xuất. Chênh lệch giữa NVL xuất thực tế và định mức được theo dõi phục vụ giá vốn.

---

### Xuất nguyên vật liệu cho MO (Issue Materials — S1)

**Phạm vi áp dụng:** Xuất NVL từ kho phục vụ lệnh sản xuất, ghi giảm tồn NVL. Phiếu được lập theo MO và theo nhu cầu định mức.

<figure><img src="../.gitbook/assets/image (115).png" alt=""><figcaption></figcaption></figure>

Vào **Menu → Sản xuất → Xuất NVL cho MO**. Chọn **Lệnh sản xuất (MO)**, hệ thống nạp danh sách NVL cần xuất theo định mức; nhập/kiểm tra số lượng xuất thực tế, kho xuất và lô, rồi **Lưu**.

> **Lưu ý:** Với NVL quản lý lô, phải chọn đúng lô theo nguyên tắc xuất kho (ví dụ FIFO). Xuất NVL cập nhật tồn kho ở phân hệ Quản lý kho.

---

### Nhập kho thành phẩm từ MO (Receipt FG — R2)

**Phạm vi áp dụng:** Nhập thành phẩm hoàn thành từ lệnh sản xuất vào kho, ghi tăng tồn thành phẩm. Là căn cứ để tính giá thành và sẵn sàng bán hàng.

<figure><img src="../.gitbook/assets/image (101).png" alt=""><figcaption></figcaption></figure>

Vào **Menu → Sản xuất → Nhập kho thành phẩm**. Chọn **Lệnh sản xuất (MO)**, nhập **Số lượng thành phẩm nhập**, kho nhập và lô (nếu có), rồi **Lưu**.

> **Lưu ý:** Số lượng nhập thành phẩm được đối chiếu với số lượng của lệnh sản xuất. Việc nhập thành phẩm ảnh hưởng tính giá vốn của kỳ.

---

### Sinh lô / Đóng gói (Gen Lot Packing) và Tháo lệnh (MO Unpack)

**Phạm vi áp dụng:** Sinh lô và đóng gói thành phẩm theo yêu cầu quản lý lô; tháo lệnh (unpack) để điều chỉnh khi cần đảo/gộp/tách lô hoặc hủy phần nhập.

Lập phiếu tương ứng theo MO, chọn mặt hàng/lô và số lượng cần đóng gói hoặc tháo, sau đó lưu.

---

### Kiểm soát chất lượng theo MO (QC MO List)

**Phạm vi áp dụng:** Gắn bước kiểm tra chất lượng vào lệnh sản xuất, liên kết với phân hệ Kiểm soát chất lượng (KCS). Xem chi tiết thao tác kiểm tra tại phân hệ KCS.

Vào **Menu → Sản xuất → QC theo MO** để xem danh sách MO cần kiểm tra và trạng thái kiểm tra chất lượng.
