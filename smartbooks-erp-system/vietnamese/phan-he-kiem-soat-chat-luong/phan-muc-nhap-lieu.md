# Phân mục nhập liệu — Phân hệ Kiểm soát chất lượng

Phân mục này hướng dẫn lập các phiếu kiểm tra chất lượng: đầu vào (IQC), trong quá trình (PQC) và đầu ra (OQC). Ba màn hình có cấu trúc tương tự, khác nhau ở điểm kiểm tra và chứng từ nguồn.

---

### Kiểm tra chất lượng đầu vào (IQC Check)

**Phạm vi áp dụng:** Kiểm tra chất lượng hàng mua khi nhập kho, gắn với phiếu nhập mua. Kết quả IQC là căn cứ chấp nhận hàng vào kho hoặc trả lại nhà cung cấp.

> **Ví dụ nghiệp vụ:** Phiếu IQC ngày 18/05/2026 cho lô NVL001 nhập theo PO26/050015 — kiểm 1.000 kg, đạt 980 kg, lỗi (NG) 20 kg do ẩm mốc.

<figure><img src="../.gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>

Vào **Menu → Kiểm soát chất lượng → IQC**. Các bước:

1. Nhấn **Thêm mới**, chọn **Phiếu nhập/PO nguồn** hoặc **Mặt hàng** cần kiểm (F3).
2. Nhập **Số lượng kiểm**, **Số lượng đạt**, **Số lượng lỗi (NG)** và chọn **Loại lỗi** theo danh mục.
3. Ghi kết luận **Đạt / Không đạt** và ghi chú.
4. Nhấn **Lưu**.

- **Nút chức năng:** Thêm mới / Lưu / Sao chép / Xóa; In phiếu kiểm; Nhập từ Excel nếu có.

> **Lưu ý:** Hàng chưa qua IQC hoặc bị kết luận NG được xử lý theo quy trình (giữ lại, trả nhà cung cấp) trước khi cho nhập chính thức.

---

### Kiểm tra chất lượng trong quá trình (PQC Check)

**Phạm vi áp dụng:** Kiểm tra chất lượng trong quá trình sản xuất, theo công đoạn hoặc lệnh sản xuất, nhằm phát hiện lỗi sớm trước khi hoàn thành thành phẩm.

Vào **Menu → Kiểm soát chất lượng → PQC**. Chọn **Lệnh sản xuất / công đoạn** cần kiểm, nhập số lượng kiểm, số lượng đạt/lỗi và loại lỗi, ghi kết luận rồi **Lưu**.

> **Lưu ý:** Kết quả PQC giúp quyết định cho chuyển công đoạn tiếp theo hay dừng để xử lý lỗi.

---

### Kiểm tra chất lượng đầu ra (OQC Check)

**Phạm vi áp dụng:** Kiểm tra chất lượng thành phẩm đầu ra trước khi nhập kho thành phẩm hoặc giao hàng. Kết quả OQC là căn cứ chấp nhận thành phẩm.

> **Ví dụ nghiệp vụ:** Phiếu OQC cho lô thành phẩm TP001 của lệnh MO26/050003 — kiểm 1.000 sản phẩm, đạt 995, lỗi 5.

<figure><img src="../.gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>

Vào **Menu → Kiểm soát chất lượng → OQC**. Chọn **Lệnh sản xuất / lô thành phẩm**, nhập số lượng kiểm, số lượng đạt/lỗi và loại lỗi, ghi kết luận rồi **Lưu**.

> **Lưu ý:** Thành phẩm bị kết luận NG được tách xử lý (sửa lại, hủy) trước khi nhập kho hoặc giao hàng.
