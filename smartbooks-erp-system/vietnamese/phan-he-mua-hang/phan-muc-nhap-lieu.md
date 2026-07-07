# Phân mục nhập liệu — Phân hệ Mua hàng

Phân mục này hướng dẫn tạo và chỉnh sửa các chứng từ đầu vào của quy trình mua hàng: Bảng giá nhà cung cấp, Yêu cầu mua hàng, Đơn đặt mua, Cập nhật đơn giá PO, Phiếu nhập kho, Trả lại hàng mua và Cập nhật hóa đơn đầu vào.

---

### Bảng giá nhà cung cấp (Vendor Price List)

**Phạm vi áp dụng:** Thiết lập đơn giá mua theo nhà cung cấp và mặt hàng để hệ thống tự lấy giá khi lập Đơn đặt mua. Nên cập nhật trước khi bắt đầu chu trình mua hàng trong kỳ.

> **Ví dụ nghiệp vụ:** Bảng giá mua tháng 05/2026 của nhà cung cấp NCC01 — vật tư NVL001 đơn giá 45.000 VND, hiệu lực từ 01/05/2026.

<figure><img src="../.gitbook/assets/image (63).png" alt=""><figcaption></figcaption></figure>

Vào **Menu → Mua hàng → Bảng giá nhà cung cấp**. Có thể lọc theo khoảng ngày, nhà cung cấp, mặt hàng, nhóm mặt hàng.

Các bước: nhấn **Thêm mới** (hoặc nhập từ Excel qua nút **Tải mẫu** rồi **Nhập**), chọn **Nhà cung cấp** (F3) và **Ngày hiệu lực**, nhập từng dòng **Mặt hàng** và **Đơn giá**, rồi **Lưu**.

- **Nút chức năng:** Xuất Excel, In bảng giá, Xóa dòng / Xóa danh sách, Thêm mới, Lưu.

> **Lưu ý:** Đơn giá trên đơn đặt mua được lấy tự động từ bảng giá còn hiệu lực; nếu sửa giá trực tiếp trên PO khác giá bảng giá, dòng đó bị ngắt liên kết nguồn giá.

---

### Yêu cầu mua hàng (Purchase Request — PR)

**Phạm vi áp dụng:** Bộ phận có nhu cầu lập phiếu yêu cầu mua vật tư/hàng hóa. Phiếu PR sau khi duyệt là căn cứ tạo đơn đặt mua; PO sẽ lấy lại các dòng PR còn số lượng chưa mua.

> **Ví dụ nghiệp vụ:** Phiếu PR26/050020 ngày 09/05/2026 — yêu cầu mua NVL001 số lượng 1.000 kg phục vụ lệnh sản xuất MO26/050003.

Vào **Menu → Mua hàng → Yêu cầu mua hàng**. Các bước:

1. Nhấn **Thêm mới**; số PR để hệ thống tự sinh khi lưu. Mặc định trạng thái Open, ngày là hôm nay, người phụ trách (PIC) là người dùng hiện tại.
2. Nhập **Ngày**, **Loại tiền / Tỷ giá** (VND mặc định 1), **Diễn giải**.
3. Nhập từng dòng chi tiết: **Mặt hàng** (F3), **Đơn vị tính**, **Số lượng yêu cầu**, ngày cần hàng.
4. Nhấn **Lưu**, sau đó trình duyệt ở phân mục xử lý.

- **Nút chức năng:** Trình / Duyệt / Từ chối, In phiếu, Tải mẫu / Nhập từ Excel, Xem nhật ký. Khi mở PR, hệ thống hiển thị cả danh sách PO đã tạo từ PR và lịch sử duyệt.

> **Lưu ý:** PR đã duyệt mới tạo được PO. Số lượng còn lại để tạo PO = số lượng yêu cầu − số lượng đã đặt mua.

---

### Đơn đặt mua (Purchase Order — PO)

**Phạm vi áp dụng:** Đặt hàng nhà cung cấp: mặt hàng, số lượng, đơn giá, thời hạn giao. PO là căn cứ để nhận hàng (nhập kho) và liên kết sang hóa đơn đầu vào. PO có thể tạo mới trực tiếp hoặc tạo từ PR đã duyệt.

> **Ví dụ nghiệp vụ:** Đơn đặt mua PO26/050015 ngày 10/05/2026, nhà cung cấp NCC01 — NVL001 số lượng 1.000 kg, đơn giá 45.000 VND, ngày giao dự kiến 18/05/2026.

<figure><img src="../.gitbook/assets/image (70).png" alt=""><figcaption></figcaption></figure>

Vào **Menu → Mua hàng → Đơn đặt mua** để mở danh sách; lọc theo kỳ / nhà cung cấp / số PO. Nhấn **Thêm mới** để nhập.

Các bước lập đơn đặt mua:

<figure><img src="../.gitbook/assets/image (71).png" alt=""><figcaption></figcaption></figure>

1. Nhấn **Thêm mới**; **Số PO** để trống, hệ thống tự sinh khi lưu (F3 để tra đơn cũ).
2. Nhập **Ngày**, chọn **Nhà cung cấp** (F3). Trường này bắt buộc.
3. Kiểm tra **Loại tiền** và **Tỷ giá** (VND mặc định 1; ngoại tệ phải nhập đúng tỷ giá).
4. Nhập **Ngày giao dự kiến**, **Thời hạn thanh toán** (F3), **Người phụ trách**, **Diễn giải VN / EN / KR**.
5. Nhập từng dòng chi tiết: **Mặt hàng** (F3), **Đơn vị tính**, **Số lượng**, **Đơn giá**, **Thuế suất**, **Chiết khấu**, **Ngày giao** của dòng. Hệ thống tự lấy đơn giá theo bảng giá nhà cung cấp.
6. Kiểm tra tổng tiền trước thuế, tiền thuế, tổng cộng rồi nhấn **Lưu**.

- **Thông tin chung (Header):** Số PO (tự sinh, F3), Ngày / Kỳ, Nhà cung cấp, Loại tiền / Tỷ giá, Ngày giao, Thời hạn thanh toán, Người phụ trách, Diễn giải.
- **Lưới chi tiết:** Mặt hàng, Đơn vị tính, Số lượng, Đơn giá, Thuế suất / Tiền thuế, Chiết khấu, Thành tiền, Ngày giao.
- **Nút chức năng:** Thêm mới / Lưu / Sao chép / Xóa / Đóng; Hoàn thành; Mở lại (ReOpen); Hủy (nhập lý do); In phiếu; Tải mẫu / Nhập từ Excel.

- **Tạo đơn đặt mua từ PR:** Khi mở PO từ một PR đã duyệt, hệ thống nạp các dòng từ PR, gắn nguồn và đặt số lượng theo phần còn lại chưa mua của PR; sau khi lưu PO, số lượng đã đặt và trạng thái PR được cập nhật lại.

> **Lưu ý khi sửa theo trạng thái:** Open sửa toàn bộ; Processing chỉ sửa một số trường và dòng chưa nhận; không lưu được ở Completed/Cancelled.

> **Kiểm tra khi lưu (hệ thống tự động):** bắt buộc Ngày, Nhà cung cấp, Loại tiền, Tỷ giá; VND phải có tỷ giá 1; phải có ít nhất một dòng chi tiết hợp lệ (mặt hàng tồn tại, đơn vị, số lượng > 0, đơn giá ≥ 0); số lượng đặt ≥ số lượng đã nhận.

---

### Cập nhật đơn giá PO (Update Unit Price PO)

**Phạm vi áp dụng:** Cập nhật hàng loạt đơn giá cho các đơn đặt mua đã lập khi giá thay đổi hoặc chốt lại giá với nhà cung cấp, thay vì mở sửa từng đơn.

Chọn kỳ và các đơn/mặt hàng cần cập nhật, nhập đơn giá mới rồi lưu. Hệ thống cập nhật lại thành tiền và thuế tương ứng.

---

### Phiếu nhập kho mua hàng (Order Receipt)

**Phạm vi áp dụng:** Nhận hàng vào kho theo đơn đặt mua, ghi tăng tồn kho và làm căn cứ đối chiếu hóa đơn. Chi tiết thao tác kho thuộc phân hệ Quản lý kho; phiếu nhập được sinh theo số lượng còn lại của PO.

<figure><img src="../.gitbook/assets/image (77).png" alt=""><figcaption></figcaption></figure>

Từ đơn đặt mua, tạo phiếu nhập kho với các dòng và số lượng lấy từ PO, kiểm tra kho nhập và số lượng thực nhận rồi lưu để ghi tăng tồn.

> **Lưu ý:** Số lượng nhận không vượt quá số lượng còn lại của PO. Sau khi nhận, số lượng đã nhận trên PO được cập nhật.

---

### Trả lại hàng mua (Return to Vendor)

**Phạm vi áp dụng:** Ghi nhận hàng trả lại nhà cung cấp sau khi đã nhập kho, làm căn cứ ghi giảm tồn kho và điều chỉnh công nợ/hóa đơn.

<figure><img src="../.gitbook/assets/image (81).png" alt=""><figcaption></figcaption></figure>

Lập phiếu trả lại tham chiếu phiếu nhập/PO gốc, chọn mặt hàng và số lượng trả, kho xuất trả, sau đó lưu.

---

### Cập nhật hóa đơn đầu vào (Update Input Invoices)

**Phạm vi áp dụng:** Đối chiếu và gắn hóa đơn VAT đầu vào với các phiếu nhập đã phát sinh, chuyển dữ liệu chi phí mua và thuế đầu vào sang phân hệ Kế toán phải trả (AP).

<figure><img src="../.gitbook/assets/image (88).png" alt=""><figcaption></figcaption></figure>

Chọn kỳ và các phiếu nhập cần gắn hóa đơn, nhập thông tin hóa đơn (số, ký hiệu, ngày), kiểm tra khớp giá trị rồi cập nhật. Sau khi cập nhật, chứng từ được liên kết sang AP.

> **Lưu ý:** Thông tin hóa đơn phải nhập đúng theo hóa đơn VAT nhận được để phục vụ đối chiếu và kê khai thuế đầu vào.
