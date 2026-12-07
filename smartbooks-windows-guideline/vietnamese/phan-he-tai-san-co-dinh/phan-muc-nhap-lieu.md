# 5.2 Phân mục nhập liệu

### Ghi tăng TSCĐ

**Nghiệp vụ áp dụng:** Khi doanh nghiệp mua mới, được cấp, được tặng hoặc phát hiện thừa tài sản cố định cần ghi nhận vào sổ sách. Phiếu ghi tăng TSCĐ cập nhật danh mục tài sản và có thể đồng thời sinh chứng từ phải trả (AP) nếu mua từ nhà cung cấp.

> **Ví dụ:** Mã TS 2017FA15 — Máy nén khí 1 bộ-HĐ 0000381-Yujin, nguyên giá 251.923.600đ, nhóm tài sản 2112 (Máy móc thiết bị), ĐVT: Bộ, số lượng 2, số tháng khấu hao 72 tháng. TK nguyên giá 2112 / TK khấu hao 21412 / TK chi phí KH 6274.

Để lập phiếu ghi tăng tài sản cố định, người dùng thực hiện như sau:

1. Nhấn **Thêm mới** hoặc nhấn **F3** để chọn phiếu cũ.
2. Nhập thông tin chung: Số phiếu, Ngày chứng từ, Kỳ kế toán.
3. Tại lưới chi tiết, nhập **Mã TSCĐ**, **Số lượng**, **Đơn giá** và **Thuế**.
4. Nhấn **Lưu** — chứng từ ở trạng thái **Chưa ghi sổ**.
5. Chuyển **Ghi sổ** để cập nhật danh mục TSCĐ vào hệ thống.

- **Thông tin chung:**
  - Số phiếu / Ngày chứng từ / Kỳ kế toán: Hệ thống tự động sinh theo quy tắc cấu hình.
  - Cách xử lý: Chọn trạng thái Chưa ghi sổ để giữ lại kiểm tra hoặc Ghi sổ để cập nhật ngay.

- **Lưới chi tiết:**
  - Mã TSCĐ: Chọn tài sản từ danh mục đã khai báo — hệ thống tự động hiển thị tên, tài khoản.
  - Số lượng / Đơn giá / Thuế: Nhập giá trị ghi tăng và thuế GTGT (nếu có).

- **Tab Phân bổ chi phí mua:**
  - Dùng để phân bổ các chi phí liên quan đến việc mua TSCĐ (vận chuyển, lắp đặt, chạy thử) vào nguyên giá tài sản.

- **Các nút chức năng:**
  - Tạo công nợ (AP): Tích chọn để đồng thời sinh chứng từ phải trả sang phân hệ AP.
  - Lưu / Sao chép / Thêm mới / Xóa / Đóng: Các thao tác tiêu chuẩn.

- **Lưu ý khi thao tác:**
  - Khi chuyển **Ghi sổ**, hệ thống cập nhật danh mục TSCĐ và không thể sửa phiếu — nếu sai phải lập phiếu điều chỉnh.
  - Chi phí mua TSCĐ (vận chuyển, lắp đặt) cần phân bổ tại tab "Phân bổ chi phí mua" để tính đúng nguyên giá theo TT200.
  - Nếu tích "Tạo công nợ (AP)", cần đảm bảo NCC đã được khai báo trong danh mục.

> **Lưu ý:** Phiếu ghi tăng TSCĐ ảnh hưởng đến cả phân hệ FA (danh mục tài sản) và AP (công nợ phải trả). Sau khi ghi sổ, tài sản sẽ xuất hiện trong bảng tính khấu hao hàng tháng.

---

### Điều chỉnh nguyên giá TSCĐ

*(Trước đây là màn "Đánh giá lại tài sản".)*

**Nghiệp vụ áp dụng:** Tăng hoặc giảm nguyên giá TSCĐ đang dùng khi nâng cấp, sửa chữa lớn, đánh giá lại theo quyết định của cấp có thẩm quyền, hoặc góp vốn / chia tách. Phần mềm tự ghi bút toán và tính lại khấu hao các tháng sau.

> **Ví dụ:** Nâng cấp máy nén khí, chi phí tập hợp trên TK 2412 là 30.000.000đ. Lập phiếu lý do **Nâng cấp, sửa chữa lớn**, tiền điều chỉnh 30.000.000đ, chọn chứng từ nguồn là phiếu mua dịch vụ nâng cấp. Ghi sổ: Nợ 2112 / Có 2412 30.000.000đ; nguyên giá và giá trị còn lại của máy tăng 30.000.000đ, khấu hao các tháng sau tính trên giá trị còn lại mới.

![](../.gitbook/assets/fa-revalue-01.png)

Để lập phiếu điều chỉnh nguyên giá, người dùng thực hiện như sau:

1. Nhấn **Thêm mới**, nhập **Ngày chứng từ**, **Diễn giải**. **Số chứng từ** được điền sẵn; nếu số đó vừa có người dùng thì khi lưu phần mềm lấy số kế tiếp.
2. Chọn **Lý do**:

| Lý do | TK đối ứng mặc định | Bút toán khi tăng (giảm thì ngược lại) |
|-------|---------------------|----------------------------------------|
| Nâng cấp, sửa chữa lớn | 2412 | Nợ TK nguyên giá / Có 2412 |
| Đánh giá lại | 412 | Nợ TK nguyên giá / Có 412 |
| Góp vốn, chia tách | 711 khi tăng, 811 khi giảm | Nợ TK nguyên giá / Có 711 (giảm: Nợ 811 / Có TK nguyên giá) |

3. Tại lưới chi tiết, chọn **Mã tài sản**. Phần mềm hiện nguyên giá, hao mòn lũy kế, giá trị còn lại, số tháng còn lại **tại ngày phiếu**.
4. Nhập **Tiền điều chỉnh**: số dương là tăng, số âm là giảm. Nếu muốn kéo dài hoặc rút ngắn thời gian khấu hao, nhập thêm **Tháng điều chỉnh** (ví dụ 12 là thêm 12 tháng, -6 là bớt 6 tháng).
5. Xem cột **Nguyên giá mới**, **GTCL mới**, **Tháng còn lại mới** để kiểm tra trước khi lưu.
6. Chọn **Cách xử lý** Ghi sổ và nhấn **Lưu** (hoặc Ctrl+S).

- **TK đối ứng:** phần mềm tự điền theo lý do và theo dấu của tiền điều chỉnh. Có thể chọn TK khác; TK tự chọn được giữ nguyên khi đổi lý do.

- **Chứng từ nguồn (chỉ dùng với lý do Nâng cấp, sửa chữa lớn):**
  - Bấm nút **[...]** ở ô **Chứng từ nguồn** để chọn phiếu đã tập hợp chi phí nâng cấp (TK 241). Có thể chọn nhiều phiếu, mỗi phiếu lấy một phần.
  - Khi ghi sổ, phần lấy từ chứng từ nguồn ghi Có đúng TK của chứng từ đó; phần còn lại ghi Có TK đối ứng.
  - Tiền điều chỉnh tự tăng bằng tổng chứng từ nguồn nếu đang nhỏ hơn. Bấm **[x]** để bỏ hết; nhấp đúp ô để xem danh sách đã chọn.
  - Một chứng từ đã gắn hết cho thẻ tài sản khác hoặc phiếu khác thì không chọn thêm được.

![](../.gitbook/assets/fa-revalue-02.png)

- **Các nút chức năng:**
  - **Bỏ ghi sổ:** trả thẻ tài sản về số trước phiếu và xóa bút toán, để sửa phiếu.
  - **Xóa:** phiếu đã ghi sổ phải **Bỏ ghi sổ** trước rồi mới xóa được.
  - **Xuất lưới:** xuất lưới chi tiết ra Excel.
  - Từ sổ cái, sổ chi tiết: nhấp đúp dòng bút toán để mở lại phiếu.

![](../.gitbook/assets/fa-revalue-03.png)

- **Lưu ý khi thao tác:**
  - Chỉ điều chỉnh **nguyên giá**, không điều chỉnh hao mòn lũy kế. Tháo dỡ một phần tài sản thì dùng màn **Ghi giảm TSCĐ, CCDC**.
  - Ngày phiếu phải sau tháng khấu hao cuối cùng đã tính. Nếu đã tính khấu hao các tháng sau ngày phiếu, phần mềm báo và không ghi sổ: xóa khấu hao các tháng đó, ghi sổ phiếu điều chỉnh rồi tính lại khấu hao.
  - Không ghi sổ được khi: tháng đã khóa sổ, tài sản đã thanh lý, giá trị còn lại sau điều chỉnh bị âm, hoặc tài sản còn giá trị mà hết số tháng khấu hao.
  - Chỉ đổi số tháng mà không đổi tiền thì phần mềm không cho lưu (trừ tài sản đã điều chỉnh nguyên giá trước đó).
  - Mức khấu hao các tháng sau = giá trị còn lại mới / số tháng còn lại mới.

> **Lưu ý:** Màn này chỉ dùng cho TSCĐ. Phiếu điều chỉnh đã ghi sổ được tính vào mục kiểm tra TSCĐ của màn **Kiểm tra cuối kỳ**, nên số trên thẻ và sổ cái vẫn khớp.

---

### Ghi giảm TSCĐ, CCDC

*(Trước đây là màn "Thanh lý tài sản".)*

**Nghiệp vụ áp dụng:** Khi tài sản cố định hoặc CCDC được thanh lý, nhượng bán, tháo dỡ một phần hoặc loại bỏ khỏi sổ sách do hết thời gian sử dụng, hư hỏng không sửa chữa được, hoặc không còn nhu cầu sử dụng. Hệ thống tự động tính giá trị còn lại và ghi nhận lãi/lỗ thanh lý. Tăng hoặc giảm nguyên giá của tài sản vẫn đang dùng (nâng cấp, đánh giá lại) thì dùng màn **Điều chỉnh nguyên giá TSCĐ**.

> **Ví dụ:** Thanh lý máy in cũ — nguyên giá 15.000.000đ, khấu hao lũy kế 12.000.000đ, giá trị còn lại 3.000.000đ. Bán thanh lý được 2.000.000đ → Lỗ thanh lý 1.000.000đ.

![](../.gitbook/assets/fa-input-01.png)

Để lập phiếu ghi giảm tài sản do thanh lý hoặc nhượng bán, người dùng thực hiện như sau:

1. Nhấn **Thêm mới** để tạo phiếu thanh lý.
2. Nhập **Số phiếu**, **Ngày chứng từ**, **Kỳ kế toán**.
3. Chọn **Cách xử lý**, **Loại tài sản**, **Loại tiền / Tỷ giá**.
4. Nhập **Khách hàng** (nếu nhượng bán), **TK Doanh thu - Chi phí** và **Diễn giải**.
5. Tại lưới chi tiết, chọn **Mã tài sản** — hệ thống tự động hiển thị thông tin tài sản.
6. Nhấn **Lưu** để hoàn tất.

- **Thông tin chung:**
  - Số phiếu / Ngày chứng từ / Kỳ kế toán / Số chứng từ: Hệ thống tự động sinh theo quy tắc cấu hình.
  - Cách xử lý: Chọn trạng thái Chưa ghi sổ hoặc Ghi sổ.
  - Loại tài sản: Chọn TSCĐ hoặc CCDC.
  - Loại tiền / Tỷ giá: Mặc định VND, tỷ giá 1.00.
  - Khách hàng: Chọn khách hàng nếu nhượng bán tài sản.
  - TK DT-CP: Tài khoản doanh thu – chi phí thanh lý (VD: TK 711 – Thu nhập khác, TK 811 – Chi phí khác).
  - Diễn giải (VN/EN): Mô tả lý do thanh lý.

- **Lưới chi tiết:**
  - Mã tài sản: Chọn tài sản cần thanh lý — hệ thống tự động hiển thị: tên tài sản, tài khoản, số lượng, nguyên giá, khấu hao lũy kế, giá trị còn lại và số tiền khấu hao trong tháng.

- **Các nút chức năng:**
  - Xem mẫu in / Xuất Excel: Xem trước hoặc xuất dữ liệu ra file Excel.
  - Thêm mới / Lưu / Xóa / Đóng: Các thao tác tiêu chuẩn.

- **Để trống TK DT-CP:**
  - Với CCDC / chi phí phân bổ có thể để trống khi không cần ghi giá trị còn lại (ví dụ khoản còn lại đã thu hồi bằng phiếu thu, phiếu chi). Phần mềm hỏi xác nhận và không ghi bút toán giá trị còn lại.
  - Với tài sản cố định còn giá trị còn lại thì bắt buộc nhập.

![](../.gitbook/assets/fa-disposal-02.png)

  > **Ví dụ:** Thanh lý hợp đồng thuê, khoản trả trước còn lại 2.722.193đ đã được bên cho thuê hoàn lại và đã hạch toán ở phiếu thu Nợ 112 / Có 242. Khi lập phiếu thanh lý, ô **Thanh lý** chọn loại chi phí phân bổ (**Allocation Expense**), để trống **TK DT-CP**.

![](../.gitbook/assets/fa-disposal-03.png)

  - Nhấn **Lưu**, phần mềm hỏi: TK DT-CP đang để trống, khi ghi sổ sẽ không hạch toán giá trị còn lại. Chọn **Có** để lưu; chọn **Không** để quay lại nhập tài khoản.

![](../.gitbook/assets/fa-disposal-04.png)

  - Nếu nhập TK DT-CP (ví dụ 811) trong trường hợp này, phần mềm ghi thêm Nợ 811 / Có 242 nên TK 242 bị giảm hai lần.
  - Thẻ đã phân bổ hết (giá trị còn lại bằng 0) thì không có câu hỏi này.
  - Tài sản cố định (ô **Thanh lý** chọn loại tài sản) còn giá trị còn lại mà để trống TK DT-CP thì phần mềm báo phải nhập tài khoản và không lưu.

- **Bỏ ghi sổ phiếu thanh lý:** tài sản trở lại trạng thái trước thanh lý, được tính khấu hao / phân bổ và lên báo cáo như bình thường.

- **Lưu ý khi thao tác:**
  - Tài sản đã thanh lý sẽ bị loại khỏi bảng tính khấu hao kể từ tháng kế toán của phiếu thanh lý.
  - Chênh lệch giữa thu nhập thanh lý và giá trị còn lại được ghi nhận vào TK 711 (lãi) hoặc TK 811 (lỗ).
  - Cần lập biên bản thanh lý TSCĐ trước khi ghi nhận trên phần mềm.

> **Lưu ý:** Phiếu thanh lý ảnh hưởng đến danh mục TSCĐ (ghi giảm), sổ kế toán (bút toán thanh lý), và báo cáo TSCĐ. Đảm bảo kỳ kế toán chưa đóng trước khi thực hiện.
