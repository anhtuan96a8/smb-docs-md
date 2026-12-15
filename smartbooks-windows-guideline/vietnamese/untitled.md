# Phím tắt được sử dụng trên phần mềm

Để tối ưu hóa tốc độ nhập liệu và xử lý chứng từ, người dùng có thể áp dụng hệ thống phím tắt sau:

| Phím tắt     | Chức năng                                  |
|--------------|--------------------------------------------|
| F3           | Tìm kiếm                                   |
| Ctrl+N       | Tạo mới                                    |
| Ctrl+S       | Lưu (màn nhập chứng từ: lưu xong mở sẵn phiếu mới) |
| Enter        | Sang ô tiếp theo khi nhập liệu (như Tab)   |
| Ctrl+D       | Xóa                                        |
| Ctrl+Q       | Đóng                                       |
| Ctrl+Shift+C | Sao chép chứng từ                          |
| Alt+D        | Sao chép dòng                              |
| F5           | Làm mới                                    |
| Alt+N        | Chứng từ tiếp theo                         |
| Alt+P        | Chứng từ trước                             |
| Alt+U        | Bỏ ghi sổ                                  |
| Ctrl+Enter   | Mở tra cứu chứng từ                        |
| Ctrl+K       | Đặt con trỏ vào ô tìm màn hình ở menu bên trái |

## Thao tác chung

### Menu bên trái

Menu các phân hệ nằm cố định bên trái cửa sổ, không che phần làm việc.

![](.gitbook/assets/general-menu-01.png)

- **Tìm màn hình:** gõ vào ô tìm (hoặc nhấn **Ctrl+K**) một phần tên màn hình, **có dấu hoặc không dấu đều được**; danh sách kết quả hiện kèm phân hệ và nhóm chứa nó. Chọn một dòng (hoặc nhấn **Enter**) để mở màn hình.

![](.gitbook/assets/general-menu-02.png)

- **Yêu thích:** rê chuột vào một màn hình trong cây menu, bấm ngôi sao để **Thêm vào Yêu thích**; bấm lại để bỏ. Tab **Yêu thích** ở đầu menu liệt kê các màn hay dùng.
- **Gần đây:** tab **Gần đây** nhớ các màn hình vừa mở; có thể **Xoá khỏi Gần đây**.
- **Thu gọn / mở rộng:** nút **☰** ở đầu menu thu menu thành dải biểu tượng phân hệ. Bấm một biểu tượng, danh sách chức năng của phân hệ bay ra, chọn màn hình cần mở rồi tự đóng lại. Bấm **☰** lần nữa để mở rộng. Cách hiển thị được ghi nhớ cho lần mở sau.

![](.gitbook/assets/general-menu-03.png)

![](.gitbook/assets/general-menu-04.png)

> Danh sách Yêu thích và Gần đây lưu riêng cho từng người dùng, từng công ty trên máy đang dùng.

### Chọn cột trên lưới

Mọi lưới nhập liệu, báo cáo và danh sách có ô **Chọn cột** ở góc trên-trái (trên cột chỉ báo dòng). Bấm vào để ẩn hoặc hiện cột theo nhu cầu mà không cần mở lại màn hình.

![](.gitbook/assets/general-column-chooser-01.png)

1. Bấm biểu tượng **Chọn cột** ở góc trên-trái lưới. Hộp **Chọn cột (số cột hiện / tổng số cột)** mở ra.
2. Tích hoặc bỏ tích từng cột. Ô **Tìm cột** giúp tìm nhanh khi có nhiều cột. Cột có biểu tượng khóa là cột bắt buộc, luôn hiện.
3. Một số màn nhập liệu gom cột theo nhóm (ví dụ **Đối tượng**, **Diễn giải**, **Hóa đơn, thuế**, **Mã thống kê**): tích nhóm để hiện cả nhóm.
4. Nhấn **OK** để áp dụng. Nhấn **Về mặc định** để trả lưới về bố cục ban đầu.

- Bố cục cột được lưu riêng cho từng người dùng và từng màn hình, mở lần sau vẫn giữ.
- Trên màn hình báo cáo, hộp chỉ cho phép ẩn lại các cột đang hiện của báo cáo đó.
- Ở các phiếu nhập (thu chi, phải trả, phải thu, kho, tài sản…) hộp này thay cho các ô tích ẩn/hiện cột và nút khôi phục bố cục trước đây.

### Kiểm tra khi lưu phiếu

Khi nhấn **Lưu** (hoặc **Ctrl+S**), các phiếu nhập liệu kiểm tra dữ liệu và báo lỗi bằng hộp thông báo:

- Dòng trống hoàn toàn được bỏ qua; dòng đã có số tiền nhưng thiếu mã (tài khoản, mã vật tư…) **không còn bị xóa lặng lẽ** mà bị báo thiếu thông tin cần nhập.
- Dòng đã có tài khoản mà số tiền bằng 0 bị chặn (trừ dòng chỉ có thuế). Phiếu kho: số lượng phải lớn hơn 0 ở nhập kho sản xuất, nhập kho khác, xuất kho cho sản xuất, xuất kho khác và chuyển kho; ở nhập kho mua hàng, trả hàng nhà cung cấp, bán hàng và hàng bán bị trả lại không cho số lượng âm, số lượng 0 chỉ được khi dòng có tiền hoặc thuế.
- Tỷ giá bằng 0 bị chặn; dòng có tiền thuế mà thiếu **Mã thuế** bị chặn.
- Chuyển kho: **kho chuyển đến** phải khác **kho chuyển đi**.
- Bút toán tổng hợp (GL, bù trừ): tổng Nợ và tổng Có quy đổi VND phải bằng nhau; mỗi dòng chỉ có Nợ hoặc Có.
- Điều chỉnh kho: nếu tài khoản đối ứng trùng tài khoản kho, phần mềm hỏi lại có vẫn lưu không vì sổ cái sẽ không đổi.

### Sao chép và tính tổng trên lưới

Bấm chuột phải trên lưới để **Sao chép ô**, **Sao chép dòng**, **Sao chép cột** hoặc **Sao chép tất cả** (dán thẳng vào Excel). Bôi đen từ 2 ô số trở lên thì menu hiện thêm **Tổng các ô đang chọn**.

![](.gitbook/assets/general-grid-copy-01.png)

### Chọn lại kỳ trên báo cáo

Trên màn kết quả báo cáo, nhấn **Chọn lại kỳ...** ở góc trái để đổi kỳ, ngày hoặc điều kiện lọc rồi **Đồng ý**. Báo cáo nạp lại ngay, không phải đóng ra màn chọn. Màn xem trước bản in cũng có nút này.

![](.gitbook/assets/general-report-period-01.png)

### Nạp lại danh mục và Cập nhật SmartBooks

![](.gitbook/assets/general-reload-list-01.png)

- **Nạp lại danh mục:** lấy các mã khách hàng, nhà cung cấp, hàng hóa… vừa tạo (kể cả tạo ở máy khác) vào các ô chọn mã trên màn đang mở.
- **Cập nhật SmartBooks:** kiểm tra và cài phiên bản mới.
