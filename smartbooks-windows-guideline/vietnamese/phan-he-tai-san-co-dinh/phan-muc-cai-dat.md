# 5.1 Phân mục cài đặt

### Danh mục nhóm TSCĐ

**Nghiệp vụ áp dụng:** Khi cần phân loại tài sản cố định theo nhóm để quản lý và trích khấu hao theo đúng quy định. Mỗi nhóm TSCĐ được gắn tài khoản hạch toán mặc định, giúp tự động hóa bút toán khi ghi tăng, khấu hao hoặc thanh lý tài sản.

> **Ví dụ:** Khai báo nhóm "Máy móc thiết bị" — TK nguyên giá 211, TK khấu hao lũy kế 2141, TK chi phí khấu hao 6274.

![](../.gitbook/assets/fa-setup-03.png)

Để khai báo nhóm tài sản cố định, người dùng thực hiện như sau:

1. Nhấn **Thêm mới** để tạo nhóm TSCĐ.
2. Nhập **Mã nhóm** và **Tên nhóm** bằng tiếng Việt và tiếng Anh.
3. Chọn **Tài khoản** hạch toán tương ứng cho nhóm.
4. Nhấn **Lưu** để hoàn tất.

- **Các trường thông tin:**
  - Mã nhóm: Mã định danh duy nhất cho nhóm TSCĐ (VD: MM – Máy móc, PT – Phương tiện).
  - Tên nhóm (VN/EN): Tên mô tả nhóm bằng tiếng Việt và tiếng Anh.
  - Tài khoản: Tài khoản nguyên giá TSCĐ gắn với nhóm (VD: TK 211, TK 213).

- **Các nút chức năng:**
  - Sao chép: Tạo bản sao từ nhóm hiện tại.
  - Thêm mới / Lưu / Xóa / Đóng: Các thao tác tiêu chuẩn.

> **Lưu ý:** Nhóm TSCĐ là cơ sở để hệ thống gán tài khoản mặc định khi ghi tăng tài sản. Nên khai báo đầy đủ trước khi nhập danh mục TSCĐ chi tiết.

---

### Danh mục tài sản cố định

**Nghiệp vụ áp dụng:** Khi cần khai báo thông tin quản lý chi tiết của từng tài sản cố định trong doanh nghiệp: thông tin nhận diện, giá trị nguyên giá, thời gian khấu hao và tài khoản hạch toán. Đây là danh mục cốt lõi phục vụ cho việc trích khấu hao hàng tháng và lập báo cáo TSCĐ.

> **Ví dụ:** Khai báo TSCĐ "Máy photocopy Ricoh MP3055" — nguyên giá 45.000.000đ, khấu hao 60 tháng, TK nguyên giá 2111, TK khấu hao lũy kế 21411, TK chi phí khấu hao 6424.

![](../.gitbook/assets/fa-setup-01.png)

Để khai báo tài sản cố định, người dùng thực hiện như sau:

1. Nhấn **Thêm mới** để tạo TSCĐ.
2. Nhập thông tin cơ bản: Mã, Tên tài sản, Nhóm, Số lượng, Nguyên giá.
3. Nhập thông tin khấu hao: Số tháng khấu hao, Ngày bắt đầu.
4. Khai báo tài khoản hạch toán cho tài sản.
5. Nhấn **Lưu** để hoàn tất.

- **Thông tin cơ bản:**
  - Mã / Tên tài sản: Mã định danh và tên đầy đủ của TSCĐ.
  - Nhóm tài sản: Chọn nhóm đã khai báo ở danh mục nhóm TSCĐ.
  - Đơn vị tính / Số lượng: Đơn vị đo lường và số lượng tài sản.
  - Ngày mua: Ngày mua hoặc ngày đưa vào sử dụng.
  - Nguyên giá: Tổng giá trị tài sản (bao gồm chi phí mua, vận chuyển, lắp đặt).
  - Số serial / Nhãn hiệu / Model / Nguồn gốc: Thông tin nhận diện thiết bị.

- **Thông tin khấu hao:**
  - Số tháng khấu hao: Thời gian sử dụng hữu ích theo quy định (VD: 36, 60, 120 tháng).
  - Ngày bắt đầu: Ngày bắt đầu trích khấu hao — hệ thống tự tính **Ngày kết thúc**.
  - Ngày / Số tiền / Số tháng khấu hao trước: Nhập nếu tài sản đã có khấu hao kỳ trước (trường hợp nhập dữ liệu giữa chừng).

- **Tài khoản hạch toán:**
  - TK nguyên giá: Tài khoản ghi nhận giá trị ban đầu (VD: TK 211).
  - TK khấu hao lũy kế: Tài khoản ghi nhận khấu hao tích lũy (VD: TK 2141).
  - TK chi phí khấu hao 1 & 2: Tài khoản chi phí khấu hao, kèm tỷ lệ % phân bổ nếu phân bổ cho nhiều bộ phận.
  - TK đánh giá lại tài sản / TK lãi-lỗ thanh lý: Tài khoản dùng khi đánh giá lại hoặc thanh lý TSCĐ.
  - Mã chi phí / Vụ việc / Lợi nhuận: Chọn mã phân bổ tương ứng cho mục đích quản trị.

- **Các nút chức năng:**
  - Xuất lưới / Nhập liệu: Xuất dữ liệu ra Excel hoặc nhập dữ liệu từ file ngoài.
  - In chứng từ: In hoặc xuất PDF theo mẫu.
  - Lưu / Sao chép / Thêm mới / Xóa / Đóng: Các thao tác tiêu chuẩn.

- **Lưu ý khi thao tác:**
  - Nguyên giá TSCĐ phải bao gồm toàn bộ chi phí liên quan đến việc đưa tài sản vào trạng thái sẵn sàng sử dụng (theo TT200 — Chuẩn mực VAS 03).
  - Nếu tài sản được phân bổ chi phí khấu hao cho nhiều bộ phận, nhập tỷ lệ % tại TK chi phí khấu hao 1 và 2 sao cho tổng bằng 100%.
  - Khi nhập dữ liệu từ Excel, đảm bảo mã nhóm TSCĐ đã tồn tại trong danh mục.

> **Lưu ý:** Sau khi khai báo, TSCĐ sẽ được đưa vào bảng tính khấu hao hàng tháng tại màn hình **Xử lý → Tính khấu hao TSCĐ**.

---

### Danh mục chi phí phân bổ

**Nghiệp vụ áp dụng:** Khi cần theo dõi và trích phân bổ định kỳ hàng tháng đối với công cụ dụng cụ (CCDC) hoặc chi phí trả trước dài hạn — tức các khoản chi có giá trị nhỏ hơn tiêu chuẩn TSCĐ nhưng được phân bổ dần vào chi phí (TK 242 — Chi phí trả trước theo TT200).

> **Ví dụ:** Khai báo CCDC "Bộ bàn ghế văn phòng" — nguyên giá 12.000.000đ, phân bổ 12 tháng, TK CCDC 242, TK chi phí phân bổ 6423.

![](../.gitbook/assets/fa-setup-02.png)

Để khai báo chi phí trả trước, người dùng thực hiện như sau:

1. Nhấn **Thêm mới** để tạo khoản chi phí phân bổ.
2. Nhập thông tin cơ bản: Mã, Tên chi phí, Số lượng, Nguyên giá.
3. Nhập thông tin phân bổ: Số tháng phân bổ, Ngày bắt đầu.
4. Khai báo tài khoản hạch toán.
5. Nhấn **Lưu** để hoàn tất.

- **Thông tin cơ bản:**
  - Mã / Tên chi phí: Mã định danh và tên mô tả khoản chi phí phân bổ.
  - Số lượng: Số lượng CCDC hoặc đơn vị chi phí.
  - Nguyên giá: Tổng giá trị chi phí cần phân bổ.

- **Thông tin phân bổ:**
  - Số tháng phân bổ: Thời gian phân bổ dần vào chi phí (VD: 6, 12, 24 tháng).
  - Ngày bắt đầu: Ngày bắt đầu phân bổ — hệ thống tự tính **Ngày kết thúc**.
  - Ngày / Số tiền / Số tháng phân bổ trước: Nhập nếu chi phí đã có phân bổ kỳ trước.

- **Tài khoản hạch toán:**
  - TK CCDC: Tài khoản ghi nhận giá trị CCDC/chi phí trả trước (VD: TK 242).
  - TK chi phí phân bổ 1 & 2: Tài khoản chi phí được phân bổ, kèm tỷ lệ % nếu phân bổ cho nhiều bộ phận.
  - Mã chi phí / Vụ việc / Lợi nhuận: Chọn mã phân bổ tương ứng.

- **Các nút chức năng:**
  - Xuất lưới / Nhập liệu: Xuất dữ liệu ra Excel hoặc nhập dữ liệu từ file ngoài.
  - In chứng từ: In hoặc xuất PDF theo mẫu.
  - Lưu / Sao chép / Thêm mới / Xóa / Đóng: Các thao tác tiêu chuẩn.

- **Lưu ý khi thao tác:**
  - Chi phí trả trước theo TT200 sử dụng TK 242; theo TT133 cũng sử dụng TK 242.
  - Số tháng phân bổ nên phù hợp với thời gian sử dụng thực tế của CCDC hoặc thời hạn hợp đồng.
  - Khi phân bổ cho nhiều bộ phận, tổng tỷ lệ % tại TK chi phí 1 và 2 phải bằng 100%.

> **Lưu ý:** Sau khi khai báo, chi phí phân bổ sẽ được đưa vào bảng tính phân bổ hàng tháng tại màn hình **Xử lý → Phân bổ chi phí trả trước**.

---

### Nguồn gốc thẻ TSCĐ / CCDC và Đưa vào sử dụng

**Nghiệp vụ áp dụng:** Gắn thẻ tài sản cố định hoặc CCDC với chứng từ đã ghi sổ (hóa đơn mua, phiếu chi, phiếu kế toán…) để nguyên giá khớp sổ cái. Tài sản mua về còn nằm ở TK 241 được **Đưa vào sử dụng** ngay trên thẻ, phần mềm tự ghi bút toán kết chuyển. Áp dụng cho cả danh mục TSCĐ và danh mục chi phí phân bổ.

> **Ví dụ:** Mua máy 150.000.000đ ghi Nợ 2411 / Có 331. Khi lắp đặt xong, chọn chứng từ này trên thẻ rồi Đưa vào sử dụng: phần mềm ghi Nợ 2112 / Có 2411: 150.000.000đ.

Các bước thực hiện:

1. Khai báo thẻ tài sản và nhấn **Lưu**.
2. Mở tab **4. Nguồn gốc**, nhấn **Chọn chứng từ**.
3. Tích chứng từ cần lấy. Chỉ lấy một phần thì sửa cột **Lấy cho thẻ**. Nhấn **Đồng ý**.

![](../.gitbook/assets/fa-source-01.png)

4. Nếu chứng từ còn ở TK 241, thẻ ở trạng thái **Chưa sử dụng** (chưa tính khấu hao, nguyên giá bằng 0).

![](../.gitbook/assets/fa-source-02.png)

5. Nhấn **Đưa vào sử dụng**, nhập **Ngày sử dụng**, **Ngày bắt đầu khấu hao** và diễn giải, nhấn **Đưa vào sử dụng**.

![](../.gitbook/assets/fa-source-03.png)

6. Phần mềm tạo phiếu kết chuyển (số GT…), thẻ chuyển sang đang sử dụng với nguyên giá bằng tổng nguồn.

![](../.gitbook/assets/fa-source-04.png)

- **Một chứng từ chia cho nhiều thẻ:** lưu các thẻ trước, chọn chứng từ rồi nhấn **Chia nhiều thẻ**; tích thẻ nhận, gõ số tiền hoặc nhấn **Chia đều**.

![](../.gitbook/assets/fa-source-05.png)

- **Đối chiếu nguồn:** nhấn **Đối chiếu nguồn** để xem mỗi chứng từ đã gắn bao nhiêu, còn lại bao nhiêu, gắn vào thẻ nào. Bấm đúp dòng để mở chứng từ.

![](../.gitbook/assets/fa-source-06.png)

- **Lưu ý khi thao tác:**
  - Thẻ đã gắn chứng từ thì nguyên giá lấy theo nguồn, không gõ tay.
  - Không gắn vượt số tiền trên chứng từ.
  - Muốn làm lại thì nhấn **Huỷ sử dụng** (chỉ khi thẻ chưa tính khấu hao và kỳ chưa khóa). Thẻ đã đưa vào sử dụng không xóa được.
  - Thẻ khai báo từ trước khi có tính năng này giữ cách nhập nguyên giá như cũ.

- **Các trường hợp khác:**
  - **Mua về dùng ngay (ghi thẳng Nợ 211x / 213x):** chọn chứng từ là xong, thẻ chuyển sang đang sử dụng với nguyên giá bằng tổng nguồn. Không cần **Đưa vào sử dụng**, không có phiếu GT.
  - **Vừa có chi phí trên 241 vừa có chứng từ Nợ 211x:** **Đưa vào sử dụng** chỉ kết chuyển phần trên 241; nguyên giá thẻ vẫn bằng tổng tất cả nguồn.
  - **CCDC:** chứng từ Nợ 153 (mua chưa dùng) hoặc Nợ 242. Nguồn trên 153 thì thẻ ở trạng thái Chưa sử dụng, **Đưa vào sử dụng** ghi Nợ 242 / Có 153 và bắt đầu phân bổ. Nguồn trên 242 thì thẻ dùng ngay. Phiếu nhập kho Nợ 153 không hiện trong danh sách; CCDC đi qua kho thì chọn phiếu xuất kho Nợ 242.
  - **Chứng từ trước ngày bắt đầu dùng tính năng** không hiện trong danh sách chọn. Tài sản mua trước đó vẫn nhập nguyên giá trên thẻ như cũ.
  - Danh sách chỉ hiện chứng từ của **chi nhánh đang đăng nhập**.
  - **Hóa đơn mua hàng, phiếu chi không còn tự cập nhật nguyên giá thẻ** theo mã tài sản trên dòng chứng từ. Nguyên giá lấy từ tab **Nguồn gốc** (hoặc nhập tay với thẻ chưa gắn chứng từ).
  - **Bỏ ghi sổ chứng từ nguồn** không tự gỡ chứng từ khỏi thẻ. Mở **Đối chiếu nguồn**, dòng có trạng thái **Không còn trên sổ cái** là chứng từ cần xử lý: ghi sổ lại, hoặc bỏ chứng từ khỏi thẻ rồi chọn chứng từ mới.
  - Màn **Tiện ích → Kiểm tra cuối kỳ**, mục **Ghi tăng TSCĐ chưa có thẻ**, liệt kê chứng từ Nợ 211x / 213x chưa gắn đủ vào thẻ.

- **Thông báo thường gặp:**

| Thông báo | Nguyên nhân | Cách xử lý |
|---|---|---|
| Không tìm thấy thẻ … Hãy lưu thẻ trước. | Chọn chứng từ hoặc chia thẻ khi thẻ chưa lưu | Nhấn **Lưu** rồi làm lại |
| Thẻ … có từ trước khi dùng nguồn gốc, không gắn chứng từ được. | Thẻ khai báo trước khi có tính năng | Nhập nguyên giá trên thẻ như cũ |
| Thẻ … đã đưa vào sử dụng. Huỷ sử dụng trước khi sửa nguồn. | Thêm, bỏ hoặc sửa chứng từ của thẻ đang sử dụng | Nhấn **Huỷ sử dụng**, sửa nguồn, rồi **Đưa vào sử dụng** lại |
| Thẻ … đã khấu hao / phân bổ, không sửa được. | Thẻ đã tính khấu hao / phân bổ, hoặc có số đã khấu hao / phân bổ đầu kỳ | Nguồn của thẻ bị khóa. Chênh lệch nguyên giá ghi bằng nghiệp vụ điều chỉnh riêng |
| TK … không dùng làm nguồn cho loại thẻ này. | Chứng từ không ghi Nợ đúng tài khoản (TSCĐ: 241x, 211x, 213x; CCDC: 153x, 242x) | Chọn đúng chứng từ, hoặc sửa tài khoản trên chứng từ |
| Vượt số tiền còn lại của chứng từ. Còn lại: … | Tổng số gán cho các thẻ lớn hơn số tiền chứng từ | Giảm cột **Lấy cho thẻ** / số chia, xem **Đối chiếu nguồn** để biết thẻ nào đang lấy |
| Chứng từ … đã bị sửa giảm, tổng gán cho thẻ vượt số trên sổ cái. | Chứng từ nguồn bị sửa giảm số tiền sau khi đã gắn vào thẻ | Sửa lại số **Lấy cho thẻ** cho bằng số mới rồi **Đưa vào sử dụng** |
| Chứng từ không còn trên sổ cái (đã bỏ ghi sổ hoặc xoá). | Chứng từ nguồn đã bị bỏ ghi sổ hoặc xóa | Ghi sổ lại chứng từ, hoặc bỏ chứng từ khỏi thẻ |
| Kỳ … đã khoá sổ. | Ngày sử dụng hoặc phiếu GT cần huỷ nằm trong kỳ đã khóa | Chọn ngày ở kỳ chưa khóa, hoặc mở khóa kỳ |
| Chưa nhập ngày sử dụng. | Để trống **Ngày sử dụng** | Nhập ngày sử dụng |
| Thẻ … chưa có TK nguyên giá. | Thẻ chưa khai báo tài khoản nguyên giá | Khai báo tài khoản trên thẻ, **Lưu** |
| Thẻ … chưa có số tháng khấu hao / phân bổ. | Thẻ chưa có số tháng sử dụng | Nhập số tháng trên thẻ, **Lưu** |
| Thẻ … không có chi phí chờ kết chuyển. | Nhấn **Đưa vào sử dụng** khi thẻ không còn nguồn trên 241 (CCDC: 153) | Không cần đưa vào sử dụng nếu nguồn đã ở 211x / 213x (CCDC: 242) |
| Thẻ … chưa đưa vào sử dụng. | Nhấn **Huỷ sử dụng** khi thẻ chưa có phiếu GT | Không cần thao tác |
| Thẻ đã đưa vào sử dụng. Huỷ sử dụng trước khi xoá. | Xóa thẻ đang sử dụng | Nhấn **Huỷ sử dụng** rồi xóa |
| Tab Nguồn gốc chỉ hiện dòng báo chưa cài đặt | Dữ liệu chưa được cập nhật cho tính năng | Liên hệ bộ phận hỗ trợ |
