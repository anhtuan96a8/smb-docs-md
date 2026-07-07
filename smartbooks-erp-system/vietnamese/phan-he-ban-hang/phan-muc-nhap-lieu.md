# Phân mục nhập liệu — Phân hệ Bán hàng

Phân mục này hướng dẫn tạo và chỉnh sửa các chứng từ đầu vào của quy trình bán hàng: Bảng giá bán, Báo giá, Đơn đặt bán, Phiếu giao hàng, Hàng bán trả lại và Cập nhật hóa đơn đầu ra.

---

### Bảng giá bán (Price List)

**Phạm vi áp dụng:** Thiết lập đơn giá bán theo khách hàng và mặt hàng để hệ thống tự lấy giá khi lập Báo giá và Đơn đặt bán. Nên cập nhật bảng giá trước khi bắt đầu chu trình bán hàng trong kỳ.

> **Ví dụ nghiệp vụ:** Bảng giá tháng 05/2026 cho khách hàng ABC — mặt hàng SP001 đơn giá 120.000 VND, hiệu lực từ 01/05/2026, số lượng đặt tối thiểu (MOQ) 100 cái.

<figure><img src="../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>

Vào **Menu → Bán hàng → Bảng giá bán** để mở danh sách. Màn hình hiển thị dạng lưới; có thể lọc theo khoảng ngày, tháng, trạng thái, khách hàng, mặt hàng hoặc nhóm mặt hàng.

Các bước nhập bảng giá:

1. Nhấn **Thêm mới** để lập bảng giá; hoặc dùng chức năng nhập từ Excel cho khối lượng lớn.
2. Chọn **Khách hàng** (F3), **Ngày hiệu lực** và **Loại tiền**.
3. Với từng dòng chi tiết: chọn **Mặt hàng**, nhập **Đơn giá**, **Số lượng tối thiểu (MOQ)** và điều kiện áp dụng.
4. Kiểm tra lại và nhấn **Lưu**.

- **Nhập từ Excel:** Nhấn **Tải mẫu** để lấy file mẫu đúng cấu trúc, điền dữ liệu, sau đó dùng **Đọc file / Nhập** để đưa vào hệ thống. Hệ thống kiểm tra dữ liệu trước khi ghi.
- **Nút chức năng:** Xuất Excel (nhiều sheet), In bảng giá, Xóa dòng / Xóa danh sách, Thêm mới, Lưu.

> **Lưu ý:** Đơn giá trên Đơn đặt bán được lấy tự động từ bảng giá còn hiệu lực. Nếu người dùng sửa đơn giá trực tiếp trên đơn hàng khác với giá bảng giá, hệ thống sẽ ngắt liên kết nguồn giá của dòng đó.

---

### Bảng báo giá (Sales Quotation — SQ)

**Phạm vi áp dụng:** Lập báo giá gửi khách hàng trước khi chốt đơn. Báo giá sau khi được duyệt có thể sinh bảng giá bán và được dùng làm nguồn để tạo Đơn đặt bán, giúp không nhập lại dữ liệu.

> **Ví dụ nghiệp vụ:** Báo giá SQ26/050007 ngày 08/05/2026 cho khách hàng ABC — 3 dòng mặt hàng, tổng giá trị 45.000.000 VND, thời hạn thanh toán 30 ngày.

Vào **Menu → Bán hàng → Báo giá**. Các bước lập báo giá:

1. Nhấn **Thêm mới**; số chứng từ để hệ thống tự sinh khi lưu.
2. Nhập **Ngày báo giá**, chọn **Khách hàng** (F3), **Loại tiền** và **Tỷ giá** (VND mặc định tỷ giá 1).
3. Chọn **Thời hạn thanh toán**, **Người phụ trách**, và nhập **Diễn giải VN / EN / KR**.
4. Nhập từng dòng chi tiết: **Mặt hàng** (F3), **Đơn vị tính**, **Số lượng**, **Đơn giá**, **Thuế suất**, **Chiết khấu**. Hệ thống tự tính thành tiền, tiền thuế và tổng cộng.
5. Nhấn **Lưu**, sau đó chuyển sang bước **Trình / Duyệt** ở phân mục xử lý.

- **Thông tin chung (Header):** Số báo giá (tự sinh, F3 để tra báo giá cũ), Ngày, Khách hàng, Loại tiền / Tỷ giá, Thời hạn thanh toán, Người phụ trách, Diễn giải.
- **Lưới chi tiết:** Mặt hàng, Đơn vị tính, Số lượng, Đơn giá, Thuế suất / Tiền thuế, Chiết khấu, Thành tiền, Tồn kho tham chiếu.
- **Nút chức năng:** Trình duyệt (Submit), Duyệt (Approve) / Từ chối (Reject) / Hủy duyệt, Hoàn thành, Hủy, In báo giá, Tải mẫu / Nhập chi tiết từ Excel, Xem nhật ký (log).

> **Kiểm tra khi lưu:** Ngày báo giá và kỳ phải hợp lệ; loại tiền VND phải có tỷ giá 1; phải có ít nhất một dòng chi tiết hợp lệ (mặt hàng tồn tại, đơn vị, số lượng > 0, đơn giá ≥ 0).

---

### Đơn đặt bán (Sales Order — SO)

**Phạm vi áp dụng:** Ghi nhận đơn hàng chính thức của khách: mặt hàng, số lượng, đơn giá, thời gian và địa chỉ giao hàng. Đơn đặt bán là căn cứ để tạo Phiếu giao hàng (xuất kho) và liên kết sang hóa đơn đầu ra.

> **Ví dụ nghiệp vụ:** Đơn đặt bán SO26/050012 ngày 10/05/2026, khách hàng thanh toán ABC, khách hàng con ABC-CN1 — mặt hàng SP001 số lượng 500 cái, đơn giá 120.000 VND, ngày giao 20/05/2026, giao tại kho khách hàng.

<figure><img src="../.gitbook/assets/image (38).png" alt=""><figcaption></figcaption></figure>

Vào **Menu → Bán hàng → Đơn đặt bán** để mở danh sách; có thể đổi kỳ để xem đơn cũ hoặc lọc theo khách hàng / số SO. Nhấn **Thêm mới** để mở màn hình nhập.

Các bước lập đơn đặt bán:

<figure><img src="../.gitbook/assets/image (39).png" alt=""><figcaption></figcaption></figure>

1. Nhấn **Thêm mới**; **Số SO** để trống, hệ thống tự sinh khi lưu (nhấn **F3** để xem/tra đơn cũ).
2. Nhập **Ngày**, chọn **Khách hàng thanh toán** (F3). Trường này bắt buộc để hệ thống nạp được số SO và thông tin liên quan.
3. Chọn **Khách hàng con** nếu tách khách nhận hàng; nếu không tách thì chọn trùng mã với khách thanh toán.
4. Kiểm tra **Loại tiền** và **Tỷ giá** (VND mặc định 1; ngoại tệ phải nhập đúng tỷ giá).
5. Nhập **Ngày giao hàng**, **Thời hạn thanh toán** (F3), **Người phụ trách**, **Địa chỉ giao hàng**, **Diễn giải VN / EN / KR**.
6. Nhập từng dòng chi tiết trong lưới: **Mặt hàng** (F3), **Đơn vị tính**, **Số lượng đặt**, **Đơn giá**, **Thuế suất**, **Chiết khấu**, **Ngày giao** của dòng. Hệ thống tự lấy đơn giá theo bảng giá còn hiệu lực và hiển thị tồn kho tham chiếu.
7. Kiểm tra tổng tiền trước thuế, tiền thuế, tổng cộng rồi nhấn **Lưu**.

- **Thông tin chung (Header):**
  - Số SO: tự sinh khi lưu, không sửa; F3 để tra đơn cũ.
  - Ngày / Kỳ: theo ngày lập và cấu hình kỳ.
  - Khách hàng thanh toán / Khách hàng con: khách thanh toán là mã khách chính; khách hàng con là nơi nhận hàng, dùng khi tạo phiếu giao hàng (S2), đóng gói và in chứng từ theo khách con.
  - Loại tiền / Tỷ giá: mặc định VND, tỷ giá 1.
  - Ngày giao hàng: ngày dự kiến xuất hàng khỏi kho.
  - Thời hạn thanh toán / Người phụ trách / Địa chỉ giao hàng / Diễn giải.
  - Báo giá nguồn: nếu đơn được tạo từ báo giá, hệ thống lưu số báo giá tham chiếu.
- **Lưới chi tiết:**
  - Mặt hàng / Đơn vị tính / Đơn vị bán: chọn mặt hàng và đơn vị; hệ thống lấy đơn giá và tồn kho.
  - Số lượng đặt / Đơn giá / Chiết khấu / Thuế suất: hệ thống tự tính thành tiền và tiền thuế theo tỷ giá.
  - Ngày giao (dòng): ngày giao dự kiến của từng mặt hàng.
- **Nút chức năng:**
  - Thêm mới / Lưu / Sao chép / Xóa / Đóng: thao tác chuẩn.
  - Hoàn thành (Complete): từ trạng thái Processing chuyển sang Completed.
  - Mở lại (ReOpen): từ Completed đưa về Processing để chỉnh sửa (cần quyền).
  - Hủy (Cancel): mở hộp thoại nhập lý do; chỉ hủy được đơn ở trạng thái Open.
  - In phiếu: in/xuất PDF đơn đặt bán theo mẫu.
  - Tải mẫu / Nhập từ Excel: tải file mẫu, điền chi tiết dòng rồi nhập vào lưới (đọc trực tiếp file Excel, không qua bước import máy chủ).
  - Tạo S2 (Phiếu giao hàng): chuyển sang màn phiếu giao hàng dựa trên dữ liệu đơn hiện tại.

- **Tạo đơn đặt bán từ báo giá:** Khi mở đơn từ một báo giá, hệ thống tự nạp các dòng chi tiết từ báo giá, gắn nguồn (báo giá / dòng báo giá) và đặt **Số lượng đặt = Số lượng báo giá − Số lượng đã giao**. Nhờ đó tránh giao vượt và không phải nhập lại.

> **Lưu ý khi sửa theo trạng thái:**
> - Trạng thái **Open**: sửa/xóa toàn bộ master và chi tiết.
> - Trạng thái **Processing**: chỉ sửa được một số trường mô tả (diễn giải, người liên hệ, ghi chú, tổng). Dòng đã giao (đã có số lượng giao) chỉ sửa được số lượng/thành tiền/chiết khấu/ghi chú; dòng chưa giao vẫn sửa đầy đủ; chỉ được xóa dòng chưa giao.
> - Không lưu được đơn ở trạng thái **Completed** hoặc **Cancelled**.

> **Kiểm tra khi lưu (hệ thống tự động):**
> - Bắt buộc: Ngày, Thời hạn thanh toán, Loại tiền, Tỷ giá, Khách hàng thanh toán, Khách hàng con.
> - Khách hàng thanh toán phải đang hoạt động; khách hàng con phải hợp lệ (trùng khách thanh toán, hoặc thuộc quan hệ cha–con, hoặc có thiết lập quan hệ đang hiệu lực).
> - Loại tiền VND phải có tỷ giá 1.
> - Phải có ít nhất một dòng chi tiết; mỗi dòng cần mặt hàng hợp lệ, ngày giao, đơn vị bán, số lượng > 0, đơn giá ≥ 0.
> - Số lượng đặt phải lớn hơn hoặc bằng số lượng đã giao; số lượng đã giao không âm.

> **Thiết lập quan hệ khách hàng cha – con:** Nếu doanh nghiệp bán cho khách thanh toán nhưng giao cho nhiều điểm nhận (khách con), cần thiết lập quan hệ cha–con **trước khi lập đơn**. Khi tạo phiếu giao hàng (S2) từ đơn, hệ thống chép khách thanh toán và khách con theo đúng thiết lập; nếu chưa thiết lập, phiếu giao/đóng gói/in có thể không đi đúng khách con.

---

### Phiếu giao hàng — Xuất kho bán hàng (S2)

**Phạm vi áp dụng:** Tạo từ đơn đặt bán để ghi giảm tồn kho và làm căn cứ xuất hóa đơn. Chi tiết thao tác kho (nhập/xuất, ghi sổ) thuộc phân hệ Quản lý kho; tại đây phiếu được sinh theo số lượng còn lại của đơn đặt bán.

<figure><img src="../.gitbook/assets/image (49).png" alt=""><figcaption></figcaption></figure>

Từ đơn đặt bán, nhấn **Tạo S2** để chuyển sang màn phiếu giao hàng với các dòng và số lượng lấy từ đơn hiện tại. Kiểm tra kho xuất, số lượng giao thực tế và lưu để ghi giảm tồn.

> **Lưu ý:** Số lượng giao không vượt quá số lượng còn lại của đơn. Sau khi giao, số lượng đã giao trên đơn được cập nhật và ràng buộc việc chỉnh sửa dòng tương ứng.

---

### Hàng bán trả lại (Sales Return)

**Phạm vi áp dụng:** Ghi nhận hàng khách trả lại sau khi đã giao, làm căn cứ nhập lại kho và điều chỉnh công nợ/hóa đơn tương ứng.

<figure><img src="../.gitbook/assets/image (98).png" alt=""><figcaption></figcaption></figure>

Lập phiếu hàng bán trả lại tham chiếu đến phiếu giao hàng/đơn gốc, chọn mặt hàng và số lượng trả, kho nhập lại, sau đó lưu. Hệ thống ghi tăng tồn kho theo mặt hàng và tạo cơ sở điều chỉnh doanh thu/công nợ.

---

### Cập nhật hóa đơn đầu ra (Matching Output Invoices)

**Phạm vi áp dụng:** Đối chiếu và gắn hóa đơn VAT đầu ra với các chứng từ bán hàng/giao hàng đã phát sinh, chuyển dữ liệu doanh thu và thuế đầu ra sang phân hệ Kế toán phải thu (AR).

<figure><img src="../.gitbook/assets/image (54).png" alt=""><figcaption></figcaption></figure>

Chọn kỳ và các phiếu giao hàng cần xuất hóa đơn, nhập/gắn thông tin hóa đơn (số, ký hiệu, ngày), kiểm tra khớp giá trị rồi cập nhật. Sau khi cập nhật, chứng từ được liên kết sang AR để theo dõi công nợ và kê khai thuế đầu ra.

> **Lưu ý:** Thông tin hóa đơn (số, ký hiệu, ngày) phải nhập đúng theo hóa đơn VAT phát hành để phục vụ đối chiếu và kê khai thuế.
