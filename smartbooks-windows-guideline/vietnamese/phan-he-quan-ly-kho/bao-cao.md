# 6.4 Báo cáo

### Báo cáo kho

**Nghiệp vụ áp dụng:** Khi cần kiểm tra, đối chiếu số liệu kho: tồn kho, chi tiết nhập xuất, thẻ kho, sổ chi tiết vật tư và tình hình tồn kho theo kỳ. Các báo cáo phục vụ cho việc quản lý kho, đối chiếu với sổ cái (TK 152/155/156) và lập báo cáo tài chính.

> **Ví dụ:** Xem báo cáo nhập xuất tồn tháng 06/2026 để đối chiếu số dư TK 152 trên sổ cái, chuẩn bị cho kiểm kê kho bán niên.

Các loại báo cáo kho:

- **Thẻ kho / Sổ chi tiết vật tư:** Theo dõi phát sinh nhập, xuất và tồn kho của từng vật tư theo trình tự thời gian — tương đương thẻ kho vật lý theo mẫu S12-DN (TT200).
- **Chi tiết nhập / Chi tiết xuất:** Kiểm tra các chứng từ nhập hoặc xuất theo khoảng thời gian, chi tiết đến từng phiếu.
- **Tổng hợp nhập / Tổng hợp xuất:** Xem số liệu nhập hoặc xuất tổng hợp theo vật tư, kho hoặc nhóm — không chi tiết đến từng chứng từ.
- **Nhập xuất tồn / Tình hình tồn kho:** Đối chiếu số dư đầu kỳ, phát sinh nhập, phát sinh xuất và tồn cuối kỳ — tương đương bảng tổng hợp NXT theo mẫu S11-DN.
- **Giao dịch kho:** Truy vết toàn bộ giao dịch kho khi cần kiểm tra chi tiết từng bút toán.

Để xem báo cáo, người dùng thực hiện như sau:

1. Chọn loại báo cáo cần xem từ danh sách.
2. Nhập khoảng thời gian vào ô **Từ ngày / Đến ngày**.
3. Chọn **Kho**, **Nhóm vật tư**, **Mã vật tư** hoặc điều kiện lọc khác nếu báo cáo yêu cầu.
4. Nhấn **Xem lưới / Xem trước** để hiển thị báo cáo, hoặc **In / Xuất Excel** để lưu trữ.

![](../.gitbook/assets/in-report-15.png)

> **Lưu ý:** Số liệu báo cáo kho chỉ chính xác sau khi đã hoàn thành quy trình xử lý 5 bước tại **Xử lý → Tính giá thành & Giá vốn**. Nếu chưa chạy quy trình, giá vốn và tồn kho có thể chưa được cập nhật.

#### Cảnh báo tồn cuối bất thường (Nhập xuất tồn)

Khi mở báo cáo **Nhập xuất tồn**, nếu có mã âm số lượng, âm giá trị, hết số lượng còn giá trị hoặc còn số lượng mà hết giá trị, phần mềm báo ngay. Chọn **Có** để mở thêm bảng chỉ gồm các mã có vấn đề; sửa chứng từ xong nhấn **F5** để kiểm lại.

### Hóa đơn chi phí chưa phân bổ hết

**Nghiệp vụ áp dụng:** Chi phí mua hàng nhập khẩu (vận chuyển, hải quan, bốc xếp…) thường ghi vào tài khoản chờ phân bổ (như 1526) rồi phân bổ dần vào các phiếu nhập kho. Báo cáo này cho biết **từng hóa đơn còn bao nhiêu chưa phân bổ**, đã nhận bởi phiếu nhập nào, và số dư các tài khoản chờ phân bổ có khớp sổ cái không. Mở từ **Kho → Báo cáo → Hóa đơn chi phí chưa phân bổ hết**.

![](../.gitbook/assets/in-report-allocpending-01.png)

1. Nhập **Từ ngày – Đến ngày** (theo ngày chứng từ chi phí) rồi nhấn **Lấy dữ liệu**. Số đã phân bổ tính đến hết ngày "Đến ngày".
2. Lưới trên liệt kê chứng từ chi phí còn số chưa phân bổ: **Tổng chi phí**, **Đã phân bổ**, **Còn lại**, phiếu nhập đã nhận, **Số ngày trôi qua** và cột **Nguồn** (AP: hóa đơn phải trả; GL: phiếu bút toán tổng hợp; CA: phiếu chi).
3. Bấm vào một dòng, lưới dưới trái hiện **các phiếu nhập đã nhận** hóa đơn đó (số phân bổ, trạng thái).
4. Lưới dưới phải **đối chiếu sổ cái** từng tài khoản chờ phân bổ: **Số dư sổ cái**, **Còn lại trên HĐ**, **Phiếu nhập chưa ghi sổ**, **Chênh lệch**. Chênh lệch khác 0 nghĩa là trên tài khoản còn dòng khác ngoài danh sách (phiếu bút toán chưa ghi sổ, phiếu thu, phân hệ khác, số dư đầu kỳ) — cần kiểm tra thêm.
5. Nhấn đúp dòng hóa đơn / phiếu để mở chứng từ; nhấn đúp phiếu nhập để mở phiếu nhập kho. Chứng từ của chi nhánh khác: đăng nhập chi nhánh đó để mở.

- Nút **Tài khoản chờ phân bổ** (cần quyền Sửa) khai danh sách tài khoản chờ phân bổ cho đơn vị; danh sách này cũng dùng cho cửa sổ chọn chứng từ (F3) ở tab **Mã chi phí khác** của phiếu nhập kho nguyên vật liệu.
- Nhấn **Xuất Excel** để lưu danh sách hóa đơn.

![](../.gitbook/assets/in-report-warning-01.png)
