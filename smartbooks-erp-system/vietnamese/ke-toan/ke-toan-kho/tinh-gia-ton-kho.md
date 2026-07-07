# Tính giá tồn kho / giá thành (Process Inventory)

**Nghiệp vụ áp dụng:** Cuối kỳ, chạy tính giá vốn tồn kho và giá thành sản phẩm theo trình tự các bước áp giá. Kết quả cập nhật giá vốn cho chứng từ xuất kho, giá thành nhập kho thành phẩm và đưa bút toán giá vốn sang sổ cái (GL).

<figure><img src="../../.gitbook/assets/ia-tinh-gia-ton-kho.png" alt=""><figcaption></figcaption></figure>

### Điều kiện trước khi tính giá

- Đã ghi sổ đầy đủ chứng từ nhập/xuất kho và sản xuất của kỳ.
- Đã **Duyệt nghiệp vụ kho** cho các chứng từ của kỳ.
- Đã cấu hình tiêu thức phân bổ (**giờ công**, **giờ máy**) nếu áp dụng.

### Phương pháp tính giá

Hệ thống tính **giá thành theo phân bước (theo công đoạn/phase)**, với hai phương pháp áp giá xuất/tồn:

- **Bình quân tháng (BQTGD):** tính giá bình quân gia quyền cho cả kỳ (tháng).
- **Bình quân liên hoàn (AGTTLNX):** tính giá bình quân theo từng dòng chứng từ, tuần tự theo thời gian.

Chi phí sản xuất được phân bổ xuống sản phẩm theo một trong các tiêu thức: **theo sản lượng hoàn thành, theo chi phí NVL trực tiếp (621), theo giờ công, theo giờ máy, theo định mức (BOM), theo số lượng chuẩn**. Chi phí gom theo nhóm 621/622/627 (NVL trực tiếp / nhân công / sản xuất chung) trên từng công đoạn.

### Trình tự các bước (chạy trong màn Xử lý theo kỳ)

1. Vào **Menu → Kế toán → Kế toán kho → Tính giá tồn kho**, chọn **Kỳ** cần tính. Màn điều phối (ProcessIN) chạy tuần tự:
   - **Ghi sổ/chốt chứng từ kho của kỳ (Release batches)** và **xóa giá cũ** của kỳ.
   - **Áp giá nhập** — xác định đơn giá nhập cho hàng mua/nhập.
   - **Tính giá bình quân** (bình quân tháng hoặc bình quân liên hoàn theo cấu hình) cho nguyên vật liệu.
   - **Tính giá thành theo công đoạn:** gom chi phí 621/622/627 theo công đoạn → **phân bổ xuống sản phẩm** theo tiêu thức đã chọn → tính đơn giá thành phẩm và **giá trị dở dang cuối kỳ (154)**.
   - **Áp giá nhập kho thành phẩm** và **áp giá chuyển kho**.
   - **Áp giá xuất** cho các chứng từ xuất kho.
   - **Áp giá vốn hàng bán (COGS)** cho hàng đã bán.
2. Theo dõi tiến trình và kết quả từng bước; xử lý cảnh báo (thiếu giá, âm tồn, chênh lệch làm tròn) nếu có.
3. Sau khi hoàn tất, hệ thống cập nhật giá vốn/giá thành và ghi bút toán giá vốn sang sổ cái.

### Nút chức năng (giao diện web)

Chọn kỳ, **Chạy/Xử lý** từng bước hoặc toàn bộ quy trình, **Xem kết quả**, **Xuất Excel**; các bước áp giá có nút **Lưu/Ghi** kết quả và chuy�