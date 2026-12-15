# 3.1 Phân mục cài đặt

### Danh mục khách hàng

**Nghiệp vụ áp dụng:** Khi cần khai báo, quản lý thông tin các đối tượng (khách hàng, nhà cung cấp) giao dịch với doanh nghiệp. Đây là danh mục cốt lõi phục vụ theo dõi công nợ chi tiết (Phải thu TK 131, Phải trả TK 331), quản lý thông tin xuất hóa đơn và tự động liên kết dữ liệu khi hạch toán.

> **Ví dụ:** Khai báo KH "Công ty CP Thương mại XYZ" — MST 0301234567, TK phải thu mặc định 131, thuế suất đầu ra 10%, loại tiền VND.

![](../.gitbook/assets/ar-general-01.png)

Để khai báo thông tin khách hàng / nhà cung cấp, người dùng thực hiện như sau:

- **Thông tin cơ bản:**
  - Mã / Tên đối tượng (KH/NCC): Nhập mã định danh và tên đầy đủ theo giấy phép đăng ký kinh doanh.
  - Là NCC / Là KH: Tích chọn vai trò đối tượng; có thể chọn đồng thời cả hai nếu vừa mua vừa bán.
  - Mã số thuế / Địa chỉ / Điện thoại / Email: Nhập thông tin liên hệ và mã số thuế để đối chiếu bảng kê thuế GTGT.

- **Thông tin mặc định:**
  - Thời hạn thanh toán: Chọn điều khoản thanh toán (00 - Tiền mặt, 01 - 30 ngày...) để tự động tính ngày đến hạn.
  - Thuế suất: Chọn mức thuế GTGT mặc định — hệ thống tự gán mã thuế này cho đối tượng khi hạch toán.
  - Tài khoản phải thu / Phải trả / Doanh thu: Gán tài khoản công nợ và doanh thu mặc định cho đối tượng.
  - Loại tiền / Tỷ giá: Chọn đồng tiền giao dịch (mặc định VND).

- **Các nút chức năng:**
  - Xuất Excel / Nhập liệu: Xuất dữ liệu ra file Excel hoặc nhập dữ liệu từ file ngoài.
  - Lưu / Sao chép / Thêm mới / Xóa / Đóng: Các thao tác tiêu chuẩn.

> **Lưu ý:** Danh mục KH/NCC dùng chung cho cả phân hệ Phải thu (AR) và Phải trả (AP). Khi tích chọn đồng thời "Là KH" và "Là NCC", đối tượng sẽ xuất hiện ở cả hai phân hệ.

- **Tra MST (lấy tên, địa chỉ theo mã số thuế):**

  Nút **Tra MST** cạnh ô **Mã số thuế** lấy tên và địa chỉ đăng ký từ dữ liệu của cơ quan thuế, không phải gõ tay. Máy cần có internet.

  1. Nhấn **Thêm mới**, nhập **Mã khách hàng**.
  2. Ở tab **1. Thông tin khách hàng**, nhập **Mã số thuế** (10 số, 10 số-3 số với chi nhánh, hoặc 12 số với cá nhân).
  3. Nhấn **Tra MST**. Phần mềm điền **Tên khách hàng** và **Địa chỉ**.
  4. Kiểm tra lại, bổ sung thông tin khác rồi nhấn **Lưu**. Tra MST không tự lưu.

![](../.gitbook/assets/ar-setup-taxlookup-01.png)

  - Ô tên hoặc địa chỉ đang có nội dung khác thì phần mềm hỏi trước khi thay.
  - Doanh nghiệp không còn hoạt động (ngừng, tạm ngừng, bỏ địa chỉ…) thì phần mềm báo trạng thái để kiểm tra trước khi giao dịch.
  - Dữ liệu tra cứu được tổng hợp từ trang của cơ quan thuế, có thể chậm vài tuần so với thay đổi mới nhất.
  - Dịch vụ tra cứu miễn phí giới hạn khoảng 100 lần mỗi 15 phút cho một đường mạng. Các máy cùng văn phòng hoặc cùng máy chủ dùng chung giới hạn này.

| Thông báo | Cách xử lý |
|---|---|
| Nhập mã số thuế trước khi tra. | Nhập mã số thuế rồi nhấn lại **Tra MST** |
| Mã số thuế không đúng: phải gồm 10 số, 10 số-3 số (chi nhánh) hoặc 12 số (cá nhân). | Sửa mã số thuế cho đúng định dạng |
| Không tìm thấy mã số thuế … trên dữ liệu cơ quan thuế. | Kiểm tra lại mã với hóa đơn / giấy phép; doanh nghiệp mới đăng ký có thể chưa có dữ liệu |
| Không kết nối được dịch vụ tra cứu MST. Kiểm tra mạng internet của máy. | Kiểm tra internet, hoặc nhập tên và địa chỉ bằng tay |
| Dịch vụ tra cứu MST đang không phản hồi. Thử lại sau. | Thử lại sau ít phút |
| Đã tra MST quá nhiều lần trong thời gian ngắn … Thử lại sau … phút. | Chờ đủ số phút báo trên màn hình rồi tra tiếp |
| Cơ quan thuế ghi nhận trạng thái: … | Đối tác không còn hoạt động bình thường; kiểm tra trước khi xuất / nhận hóa đơn |

![](../.gitbook/assets/ar-setup-taxlookup-02.png)

- **Tài khoản ngân hàng của người mua trên hóa đơn điện tử (V-Invoice Viettel):**

  Tab **3. Ngân hàng trên hóa đơn** của danh mục khách hàng có ô **Số tài khoản** và **Tên ngân hàng**. Hóa đơn điện tử chỉ in thông tin ngân hàng của người mua khi khách hàng đó được tích ô **Hiện tài khoản ngân hàng trên hóa đơn điện tử** (mặc định không tích). Khách hàng nào không tích thì hóa đơn không có phần ngân hàng của người mua, dù đã nhập số tài khoản.
