# Nhập chứng từ phải trả (Hóa đơn nhà cung cấp)

**Nghiệp vụ áp dụng:** Ghi nhận hóa đơn mua hàng hóa, dịch vụ từ nhà cung cấp — theo dõi công nợ phải trả (TK 331) và hạch toán chi phí/kho tương ứng, kèm thuế GTGT đầu vào. Màn hình còn cho phép phân bổ chi phí mua vào giá trị hàng nhập kho (liên kết phiếu nhập kho mua hàng).

> **Ví dụ nghiệp vụ:** _(Dùng dữ liệu thật từ ảnh khi có ảnh.)_ Ví dụ minh họa: nhận hóa đơn phí thuê máy — Nợ TK 6427 số tiền 5.800.000đ, VAT 8% là 464.000đ, TK công nợ 3311, tổng thanh toán 6.264.000đ.

<figure><img src="../../.gitbook/assets/ap-nhap-chung-tu-phai-tra.png" alt=""><figcaption></figcaption></figure>

### Bố cục màn hình

Màn hình gồm phần **Thông tin chung** (nhà cung cấp, hóa đơn, tài khoản công nợ, tiền tệ) và các tab:

- **Chi tiết:** các dòng tài khoản chi phí/hàng hóa, số lượng, đơn giá, thành tiền, thuế.
- **Chi tiết thuế:** bảng thuế GTGT theo từng dòng (số hóa đơn, sêri, thuế suất, tiền thuế) phục vụ bảng kê thuế.
- **Phân bổ:** phân bổ chi phí mua vào giá trị hàng của phiếu nhập kho mua hàng (khi có liên kết phiếu nhập).

### Các bước nhập một hóa đơn mua

1. Nhấn **Thêm mới**. **Số chứng từ** hiển thị `<NEW>` (hệ thống sinh khi lưu; **F3** để mở/tra phiếu cũ). **Ngày chứng từ** = hôm nay, **Kỳ** tự điền.
2. Nhập/kiểm tra **Ngày chứng từ** và **Kỳ kế toán** (phải thuộc kỳ đang mở).
3. Chọn **Mã nhà cung cấp** (F3). Hệ thống tự điền **Tên NCC**, gợi ý **Tài khoản công nợ (331…)**, **Loại tiền**, **Điều khoản thanh toán**. Nếu NCC chưa có, nhấn **Tạo mới NCC** để thêm nhanh.
4. Nhập thông tin hóa đơn: **Số hóa đơn**, **Ngày hóa đơn**, **Số sêri**, **Mẫu hóa đơn** theo hóa đơn GTGT nhận được.
5. Kiểm tra **Loại tiền**, **Tỷ giá** (VND = 1); nhập **Diễn giải VN/EN/KR**.
6. Nhập từng dòng ở tab **Chi tiết**:
   - **Tài khoản** chi phí/kho (bên Nợ) — F3 để tra.
   - **Mã vật tư** (nếu là hàng hóa), **Số lượng**, **Đơn vị tính**, **Đơn giá** → hệ thống tự tính **Thành tiền**.
   - **Thuế suất** → hệ thống tự tính **Tiền thuế** cho dòng.
   - Mã chi phí/vụ việc/lợi nhuận nếu tài khoản yêu cầu.
7. Kiểm tra tab **Chi tiết thuế** (mỗi dòng chịu thuế có một dòng thuế tương ứng: số HĐ, sêri, thuế suất, trị giá trước thuế, tiền thuế).
8. Kiểm tra **Tổng chưa thuế / Tổng thuế / Tổng thanh toán** rồi nhấn **Lưu**.
9. Nhấn **Ghi sổ (Rlsed)** khi hoàn tất kiểm tra.

### Phân bổ chi phí mua vào hàng nhập kho

Khi hóa đơn là chi phí mua kèm hàng nhập kho (ví dụ chi phí vận chuyển cần cộng vào giá vốn hàng):

1. Liên kết **phiếu nhập kho mua hàng (R1)** liên quan (chọn từ danh sách phiếu nhập).
2. Mở tab **Phân bổ**, chọn **phương pháp phân bổ** (theo giá trị/số lượng...).
3. Nhấn **Phân bổ** để hệ thống chia chi phí vào từng mặt hàng của phiếu nhập.
4. Kiểm tra kết quả rồi **Lưu**.

### Giải thích các trường

- **Thông tin chung:**
  - Số chứng từ / Ngày / Kỳ: kỳ tự theo tháng của ngày chứng từ.
  - Mã / Tên nhà cung cấp; Tài khoản công nợ (mặc định theo NCC).
  - Số hóa đơn / Ngày hóa đơn / Sêri / Mẫu HĐ: theo hóa đơn đầu vào, dùng lên bảng kê thuế và kiểm tra trùng.
  - Điều khoản / Ngày thanh toán: quản trị dòng tiền.
  - Loại tiền / Tỷ giá; Diễn giải VN/EN/KR.
  - Tổng: Tổng chưa thuế, Tổng thuế, Tổng thanh toán (hệ thống tự cộng từ lưới).
- **Tab Chi tiết:** Tài khoản, Mã vật tư, Số lượng, ĐVT, Đơn giá, Thành tiền, Thuế suất, Tiền thuế, Mã chi phí/vụ việc/lợi nhuận.
- **Tab Chi tiết thuế:** Số HĐ, Sêri, Mẫu HĐ, Ngày HĐ, Thuế suất, Trị giá trước thuế, Tiền thuế.

> **Cách tính thuế mỗi dòng:** Tiền thuế (nguyên tệ) = Thuế suất × Thành tiền (nguyên tệ) ÷ 100; Tiền thuế (VND) = Tiền thuế nguyên tệ × Tỷ giá. Tổng chứng từ = tổng thành tiền + tổng thuế.

### Nút chức năng (giao diện web)

**Thêm mới**, **Sao chép** (tạo phiếu mới từ phiếu hiện tại, cấp số mới), **Xóa**, **Lưu**, **Ghi sổ** (Rlsed), **Bỏ ghi sổ** (Unrelease), **Tạo mới NCC**, **Phân bổ**, **In**, **Xuất Excel**, **Đóng**. Khi phiếu đã **Ghi sổ**, form và lưới bị khóa sửa.

> **Hệ thống tự kiểm tra khi Lưu:**
> - Kỳ không đóng; ngày chứng từ thuộc đúng kỳ; số chứng từ đúng quy tắc và không trùng trong kỳ.
> - Bắt buộc: mã nhà cung cấp, loại tiền, tỷ giá > 0, điều khoản thanh toán, tài khoản công nợ hợp lệ.
> - Phải có ít nhất một diễn giải và một dòng chi tiết; số lượng/đơn giá/thành tiền/tiền thuế không âm.
> - Nếu có tiền thuế, dòng phải có mã thuế; hệ thống kiểm tra **trùng số hóa đơn** theo nhà cung cấp/sêri.
> - Một hóa đơn AP chỉ dùng **một loại tiền** trên các dòng chi tiết.

> **Lưu ý:** Lưu ở trạng thái Chưa ghi sổ để kiểm tra; **Ghi sổ** khi hoàn tất — khi đó bút toán được đưa sang sổ cái (GL). Chứng từ đã ghi sổ phải **Bỏ ghi sổ** trước khi sửa (không bỏ ghi sổ được nếu kỳ đã đóng).

> **Liên kết phân hệ:** Phần lớn hóa đơn mua có thể chuyển tự động từ phân hệ Mua hàng (Cập nhật hóa đơn đầu vào) sang AP; khi đó phiếu AP giữ liên kết phiếu nhập kho gốc.
