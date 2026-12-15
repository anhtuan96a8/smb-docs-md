# 4.2 Phân mục nhập liệu

### Phiếu chi (Chi tiền mặt / Chi ngân hàng)

**Nghiệp vụ áp dụng:** Ghi nhận các khoản chi tiền mặt từ quỹ hoặc chi qua ngân hàng: chi thanh toán nhà cung cấp, chi lương, chi mua vật tư, chi tạm ứng, hoàn ứng. Hệ thống có hai màn riêng:
  - **Chi tiền mặt:** Chi từ quỹ tiền mặt (TK 111).
  - **Chi ngân hàng:** Chi qua tài khoản ngân hàng (TK 112).

> **Ví dụ nghiệp vụ:** Phiếu chi PC26/040025 ngày 29/04/2026 — chi tiền mặt thanh toán CÔNG TY TNHH LLVK mua đồ ăn cho ký túc xá theo HĐ 00003076, số tiền 2.664.000đ — Nợ TK 3311 / Có TK 1111.

![](../.gitbook/assets/ca-input-01.png)

Để nhập phiếu chi, người dùng thực hiện như sau:

1. Nhấn **Thêm mới** để tạo phiếu chi mới, hoặc nhấn **F3** tại **Số tham chiếu** để tìm phiếu cũ.
2. Nhập **Ngày chứng từ**, kiểm tra **Tháng kế toán** và **Số chứng từ**.
3. Chọn **Cách xử lý**. Nên giữ Chưa ghi sổ khi phiếu còn chờ kiểm tra, chuyển sang Ghi sổ khi đã duyệt chi và cần ghi sổ.
4. Chọn **Tài khoản tiền** phù hợp với màn hình: 111 cho chi tiền mặt, 112 cho chi ngân hàng.
5. Nhập **Người nhận tiền**, **Địa chỉ** và **Lý do chi VN / EN / KR**.
6. Nếu chi để thanh toán công nợ AP, nhấn **F3** tại **Phải trả** để liên kết chứng từ gốc. Cửa sổ chọn chứng từ có ô **Lấy diễn giải theo chứng từ** (mặc định tích): tích thì **Lý do chi** lấy theo diễn giải của hóa đơn được chọn; bỏ tích thì giữ nguyên lý do chi đã nhập trên phiếu. Người nhận tiền vẫn lấy theo nhà cung cấp của hóa đơn. Lựa chọn được nhớ trong lúc màn hình còn mở.

![](../.gitbook/assets/ca-input-f3-desc-01.png)
7. Nhập các dòng chi tiết: tài khoản đối ứng, số tiền, thông tin hóa đơn/thuế, mã nhân viên hoặc mã KH/NCC nếu cần theo dõi.
8. Kiểm tra **Tổng tiền** và nhấn **Lưu**; sau đó in phiếu chi hoặc ghi sổ theo quy trình.

- **Thông tin chung:**
  - Số tham chiếu: Mặc định `<NEW>` khi thêm mới; nhấn **F3** để tìm chứng từ cũ.
  - Ngày chứng từ / Tháng kế toán / Số chứng từ: Hệ thống tự động hiển thị theo ngày hiện tại và quy tắc cấu hình.
  - Người nhận tiền / Địa chỉ: Nhập tên và địa chỉ đơn vị/cá nhân nhận tiền.
  - Tài khoản tiền / Loại tiền / Tỷ giá: Chọn tài khoản tiền mặt/tiền gửi và loại tiền tệ (mặc định VND).
  - Tỷ giá đích danh: Để trống để hệ thống tự tính tỷ giá xuất quỹ; tích chọn nếu muốn nhập thủ công tỷ giá cụ thể.
  - Phải trả / Chứng từ gốc: Nhấn **F3** để liên kết với chứng từ AP liên quan.
  - Lý do chi VN / EN / KR: Nhập diễn giải lý do chi theo từng ngôn ngữ.

- **Lưới chi tiết:**
  - Tài khoản đối ứng / Diễn giải: Nhập TK đối ứng và nội dung từng dòng định khoản.
  - Thuế suất / Tiền thuế: Chọn % thuế — hệ thống tự động tính tiền thuế từng dòng.
  - Số HĐ / Số seri / Mẫu HĐ / Ngày HĐ: Nhập thông tin hóa đơn GTGT để lên bảng kê thuế.
  - Mã NV / Mã KH / NCC: Nhập mã nhân viên, khách hàng hoặc nhà cung cấp liên quan.

- **Các nút chức năng:**
  - P. trước / P. sau: Duyệt chứng từ liền kề.
  - Xuất lưới / Nhập liệu: Xuất dữ liệu ra Excel hoặc nhập dữ liệu từ file ngoài.
  - Tệp mẫu: Xuất mẫu Excel để nhập dữ liệu chi tiết trước khi nhập dữ liệu.
  - In chứng từ: In hoặc xuất PDF theo mẫu.
  - Lưu / Sao chép / Thêm mới / Xóa / Đóng: Các thao tác tiêu chuẩn.

- **Lưu ý khi thao tác:**
  - Với chi tiền mặt, tài khoản tiền phải là tài khoản 111; với chi ngân hàng, dùng tài khoản 112 theo tài khoản ngân hàng thực chi.
  - Khi liên kết chứng từ AP, nhập đúng nhà cung cấp và số tiền chi để công nợ phải trả giảm đúng hóa đơn.
  - Nếu dòng chi có VAT, cần nhập mã thuế và thông tin hóa đơn để lên bảng kê thuế đầu vào.
  - Với tài khoản công nợ, cần nhập mã khách hàng/nhà cung cấp tương ứng; với tài khoản quản trị, nhập đủ mã chi phí/vụ việc/lợi nhuận nếu hệ thống yêu cầu.
  - Chứng từ ở trạng thái Đã ghi sổ muốn sửa cần bỏ ghi sổ hoặc lập chứng từ điều chỉnh theo quy trình kiểm soát.

- **Cảnh báo mua hàng từ 5 triệu trả tiền mặt:**

  Hàng hóa, dịch vụ mua vào từ **5.000.000đ** (gồm thuế GTGT) mà trả bằng tiền mặt thì không được khấu trừ thuế GTGT. Khi lưu phiếu chi tiền mặt, phần mềm cộng các khoản của **cùng nhà cung cấp, cùng ngày mua** (gồm cả những phiếu chi tiền mặt khác đã lưu); nếu từ 5.000.000đ trở lên sẽ hỏi trước khi lưu.

  > **Ví dụ:** Ngày 08/12/2026 đã lập phiếu chi PC26/120004 trả 2.500.000đ cho Công ty TNHH Thương mại Mẫu (Nợ 331). Cùng ngày lập tiếp phiếu chi 3.000.000đ cho chính nhà cung cấp này. Tổng trong ngày là 5.500.000đ nên khi nhấn **Lưu**, phần mềm hiện cảnh báo, liệt kê nhà cung cấp, ngày mua, tổng tiền và các phiếu đã cộng.

![](../.gitbook/assets/ca-input-cash5m-02.png)

![](../.gitbook/assets/ca-input-cash5m-01.png)

  - Chọn **Có**: vẫn lưu phiếu.
  - Chọn **Không**: quay lại phiếu để sửa, chưa lưu gì. Nên chuyển sang thanh toán qua ngân hàng.
  - Chỉ xét dòng trả công nợ (331), thuế đầu vào (133) hoặc dòng có tiền thuế. Nên chọn mã nhà cung cấp và ngày hóa đơn trên dòng để phần mềm cộng đúng: dòng có ngày hóa đơn thì cộng theo ngày hóa đơn, không có thì theo ngày phiếu chi; dòng không chọn mã nhà cung cấp thì cộng theo **Người nhận tiền**.
  - Chỉ cảnh báo, không chặn. Các phiếu đã lưu dù vượt 5 triệu vẫn được liệt kê ở **Tiện ích > Kiểm tra cuối kỳ**, mục **Chi tiền mặt từ 5 triệu**, để rà lại trước khi kê khai thuế.

> **Hệ thống tự kiểm tra khi Lưu:**
> - Số chứng từ bắt buộc nhập, 4 ký tự cuối phải là số và không được trùng trong cùng kỳ.
> - Ngày chứng từ phải thuộc đúng tháng kế toán và kỳ kế toán chưa đóng.
> - Tài khoản tiền, loại tiền và tỷ giá là bắt buộc; tỷ giá phải lớn hơn 0.
> - Phải có ít nhất một dòng chi tiết; tài khoản đối ứng phải hợp lệ trong phân hệ tiền.
> - Số tiền trên dòng không được âm.
> - Nếu có tiền thuế và bật theo dõi thuế, dòng chi tiết phải có mã thuế.
> - Nếu tài khoản yêu cầu mã đối tượng hoặc mã phân bổ, hệ thống sẽ yêu cầu nhập trước khi lưu.

> **Lưu ý:** Sau khi Lưu, phiếu chi ở trạng thái Chưa ghi sổ. Chuyển sang Ghi sổ để phản ánh sang Sổ Cái GL, hoặc dùng **Ghi sổ nhiều chứng từ** để ghi sổ hàng loạt.

---

### Phiếu thu (Thu tiền mặt / Thu ngân hàng)

**Nghiệp vụ áp dụng:** Ghi nhận các khoản tiền nhận được từ khách hàng hoặc các nguồn thu khác: thu tiền bán hàng, thu hồi tạm ứng, thu lãi ngân hàng. Hệ thống có hai màn riêng:
  - **Thu tiền mặt:** Thu vào quỹ tiền mặt (TK 111).
  - **Thu ngân hàng:** Thu qua tài khoản ngân hàng (TK 112).

> **Ví dụ nghiệp vụ:** Phiếu thu PT26/010001 ngày 14/01/2026 — thu tiền mặt từ CÔNG TY CỔ PHẦN I.T.C VIỆT NAM thanh toán theo HĐ 283, số tiền 896.400đ — Nợ TK 1111 / Có TK 1311.

![](../.gitbook/assets/ca-input-02.png)

Để nhập phiếu thu, người dùng thực hiện như sau:

1. Nhấn **Thêm mới** để tạo phiếu thu mới, hoặc nhấn **F3** tại **Số tham chiếu** để tìm phiếu cũ.
2. Nhập **Ngày chứng từ**, kiểm tra **Tháng kế toán** và **Số chứng từ**.
3. Chọn **Cách xử lý**. Nên giữ Chưa ghi sổ khi phiếu còn chờ đối chiếu, chuyển sang Ghi sổ khi đã xác nhận thu tiền.
4. Chọn **Tài khoản tiền** phù hợp với màn hình: 111 cho thu tiền mặt, 112 cho thu ngân hàng.
5. Nhập **Người trả tiền**, **Địa chỉ** và **Lý do thu VN / EN / KR**.
6. Nếu thu tiền cho hóa đơn AR, nhấn **F3** tại **Phải thu** để liên kết chứng từ gốc. Cửa sổ chọn chứng từ có ô **Lấy diễn giải theo chứng từ** (mặc định tích): bỏ tích thì giữ nguyên lý do thu đã nhập trên phiếu.
7. Nhập các dòng chi tiết: tài khoản đối ứng, số tiền, thông tin hóa đơn/thuế, mã nhân viên hoặc mã KH/NCC nếu cần theo dõi.
8. Kiểm tra **Tổng tiền** và nhấn **Lưu**; sau đó in phiếu thu hoặc ghi sổ theo quy trình.

- **Thông tin chung:**
  - Số tham chiếu: Mặc định `<NEW>` khi thêm mới; nhấn **F3** để tìm chứng từ cũ.
  - Ngày chứng từ / Tháng kế toán / Số chứng từ: Hệ thống tự động hiển thị theo ngày hiện tại và quy tắc cấu hình.
  - Người trả tiền / Địa chỉ: Nhập tên và địa chỉ đơn vị/cá nhân trả tiền.
  - Tài khoản tiền / Loại tiền / Tỷ giá: Chọn tài khoản tiền mặt/tiền gửi và loại tiền tệ (mặc định VND).
  - Phải thu / Chứng từ gốc: Nhấn **F3** để liên kết với chứng từ AR liên quan.
  - Lý do thu VN / EN / KR: Nhập diễn giải lý do thu theo từng ngôn ngữ.

- **Lưới chi tiết:**
  - Tài khoản đối ứng / Diễn giải: Nhập TK đối ứng và nội dung từng dòng định khoản.
  - Thuế suất / Tiền thuế: Chọn % thuế — hệ thống tự động tính tiền thuế từng dòng.
  - Số HĐ / Số seri / Mẫu HĐ / Ngày HĐ: Nhập thông tin hóa đơn GTGT để lên bảng kê thuế.
  - Mã NV / Mã KH / NCC: Nhập mã nhân viên, khách hàng hoặc nhà cung cấp liên quan.

- **Các nút chức năng:**
  - P. trước / P. sau: Duyệt chứng từ liền kề.
  - Xuất lưới / Nhập liệu: Xuất dữ liệu ra Excel hoặc nhập dữ liệu từ file ngoài.
  - Tệp mẫu: Xuất mẫu Excel để nhập dữ liệu chi tiết trước khi nhập dữ liệu.
  - In chứng từ: In hoặc xuất PDF theo mẫu.
  - Lưu / Sao chép / Thêm mới / Xóa / Đóng: Các thao tác tiêu chuẩn.

- **Lưu ý khi thao tác:**
  - Với thu tiền mặt, tài khoản tiền phải là tài khoản 111; với thu ngân hàng, dùng tài khoản 112 theo tài khoản ngân hàng thực nhận.
  - Khi liên kết chứng từ AR, số tiền thu không được vượt số tiền còn phải thu của chứng từ gốc.
  - Nếu dòng thu có VAT, cần nhập mã thuế và thông tin hóa đơn để lên bảng kê thuế đúng.
  - Với tài khoản công nợ, cần nhập mã khách hàng/nhà cung cấp tương ứng; với tài khoản quản trị, nhập đủ mã chi phí/vụ việc/lợi nhuận nếu hệ thống yêu cầu.
  - Chứng từ ở trạng thái Đã ghi sổ muốn sửa cần bỏ ghi sổ hoặc lập chứng từ điều chỉnh theo quy trình kiểm soát.

> **Hệ thống tự kiểm tra khi Lưu:**
> - Số chứng từ bắt buộc nhập, 4 ký tự cuối phải là số và không được trùng trong cùng kỳ.
> - Ngày chứng từ phải thuộc đúng tháng kế toán và kỳ kế toán chưa đóng.
> - Tài khoản tiền, loại tiền và tỷ giá là bắt buộc; tỷ giá phải lớn hơn 0.
> - Phải có ít nhất một dòng thu; tài khoản đối ứng phải hợp lệ trong phân hệ tiền.
> - Số tiền trên dòng không được âm.
> - Nếu có tiền thuế và bật theo dõi thuế, dòng chi tiết phải có mã thuế.
> - Nếu liên kết chứng từ AR, hệ thống kiểm tra không cho thu vượt số phải thu còn lại theo từng loại tiền.
> - Nếu tài khoản yêu cầu mã đối tượng hoặc mã phân bổ, hệ thống sẽ yêu cầu nhập trước khi lưu.

> **Lưu ý:** Sau khi Lưu, phiếu thu ở trạng thái Chưa ghi sổ. Chuyển sang Ghi sổ để phản ánh sang Sổ Cái GL.

---

### Nhập chi tiết phiếu thu / phiếu chi từ Excel

**Nghiệp vụ áp dụng:** Nhập nhanh các dòng chi tiết của phiếu thu, phiếu chi (tiền mặt và ngân hàng) từ file Excel thay vì gõ từng dòng trên lưới.

Để nhập, người dùng thực hiện như sau:

1. Chọn **Loại tiền** ở phần thông tin chung của phiếu trước khi nhập.
2. Tích ô **Nhập liệu**, nhấn **Tệp mẫu** để lấy file mẫu mới nhất và điền các dòng chi tiết.
3. Chọn file Excel đã điền, nhấn **Nhập liệu**. Các dòng trong file thay toàn bộ dòng đang có trên lưới.
4. Kiểm tra lại lưới, tổng tiền rồi nhấn **Lưu**.

- **Các cột mới trong file mẫu:**

| Cột Excel | Ý nghĩa | Ghi chú |
|---|---|---|
| UOM | Đơn vị tính | |
| Quantity | Số lượng | |
| Cury Unit Price | Đơn giá nguyên tệ | Để trống thì lấy Cury Amount chia Quantity |
| Unit Price | Đơn giá quy đổi | Để trống thì lấy đơn giá nguyên tệ nhân Cury Rate |
| Cost Center | Mã chi phí | |
| Job Center | Mã vụ việc | |
| Profit Center | Mã lợi nhuận | |

- **Lưu ý khi thao tác:**
  - **Loại tiền** lấy theo phần thông tin chung trên phiếu, không đọc từ file Excel. Tỷ giá lấy theo cột **Cury Rate** trong file.
  - Cột **Description VN / EN / KR** để trống thì lấy theo **Lý do chi / Lý do thu VN / EN / KR** trên phiếu.
  - Cột **Amount** để trống thì lấy Cury Amount nhân Cury Rate.
  - Cột tiền thuế để trống thì phần mềm tự tính theo thuế suất của mã thuế (**Tax ID**).

---

### Kiểm tra dữ liệu khi nhập nhiều chứng từ từ Excel

**Nghiệp vụ áp dụng:** Khi nhập hàng loạt phiếu thu, phiếu chi từ file Excel qua menu **Nhập liệu → Nhập liệu từ Excel** (phân hệ **Thu tiền** / **Chi tiền**). Hệ thống kiểm tra toàn bộ số chứng từ trong file trước khi ghi bất kỳ dòng nào. Các bước nhập xem mục **Nhập liệu từ Excel** trong phần Cài đặt hệ thống.

- **Lỗi chặn (nền đỏ):**
  - Chứng từ đã ghi sổ: số chứng từ trong file trùng chứng từ đang **Đã ghi sổ**. Bỏ ghi sổ chứng từ đó trước khi nhập lại.
  - Tài khoản, tài khoản tiền, mã khách hàng / nhà cung cấp, mã nhân viên, mã thuế không có trong danh mục; tài khoản không phải tài khoản chi tiết; tài khoản tiền không phải 111 hoặc 112. Sửa trong file Excel hoặc sửa trên lưới.

- **Cảnh báo (nền vàng):**
  - Chứng từ đang **Chưa ghi sổ**: vẫn được nhập, dữ liệu cũ của chứng từ này bị ghi đè.
  - Tháng/năm trong số chứng từ không khớp **Ngày chứng từ**: kiểm tra lại số và ngày trong file.

- **Thứ tự kiểm tra:**
  1. Hệ thống kiểm tra tất cả số chứng từ trong file một lần trước khi nhập.
  2. Còn dòng đỏ thì không nhập dòng nào. Nếu chứng từ đã có bút toán trên Sổ Cái, khi nhấn **Nhập liệu** hệ thống báo lỗi và dừng; cần xử lý bút toán đó trước.
  3. Chỉ có cảnh báo vàng thì vẫn được nhập tiếp.

- **Lưu ý khi thao tác:**
  - Đọc cột **Thông tin lỗi/cảnh báo** để biết lý do cụ thể của từng dòng.
  - Có thể sửa trực tiếp trên lưới (ngày, số tiền, tài khoản…) thay vì sửa file Excel rồi đọc lại. Sau khi sửa, hệ thống tự kiểm tra lại và cập nhật màu, cột cảnh báo. Riêng cột **Thông tin lỗi/cảnh báo** không sửa được.
  - Chứng từ nhập từ Excel ở trạng thái **Chưa ghi sổ**; cần ghi sổ riêng tại màn chứng từ hoặc **Ghi sổ nhiều chứng từ**.
