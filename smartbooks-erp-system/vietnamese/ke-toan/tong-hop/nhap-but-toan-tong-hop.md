# Nhập bút toán tổng hợp (Journal Transactions)

**Nghiệp vụ áp dụng:** Hạch toán các nghiệp vụ phát sinh không thuộc phân hệ chuyên trách: bút toán điều chỉnh, phân bổ chi phí trả trước (Nợ 642 / Có 142), trích trước chi phí (Nợ 642 / Có 335), kết chuyển lãi/lỗ cuối kỳ (Nợ 911 / Có 421). Ngoài nhập tay, màn hình cho phép lấy dữ liệu từ chứng từ mua hàng (nhập kho mua — AP) để tạo bút toán.

> **Ví dụ nghiệp vụ:** _(Dùng dữ liệu thật từ ảnh khi có ảnh.)_ Ví dụ minh họa: trích BHXH/BHYT/BHTN phần Công ty trả — Nợ TK 6271 / Có TK 3383, số tiền 7.991.550đ.

<figure><img src="../../.gitbook/assets/gl-nhap-but-toan-tong-hop.png" alt=""><figcaption></figcaption></figure>

### Bố cục màn hình

Màn hình gồm hai phần:

- **Thông tin chung (Header):** số chứng từ, ngày, kỳ, loại tiền, tỷ giá, diễn giải.
- **Lưới chi tiết định khoản:** mỗi dòng là một cặp định khoản gồm **Tài khoản** và **Tài khoản đối ứng** kèm **số tiền** — tương ứng một bút toán Nợ/Có.

### Các bước nhập một chứng từ

1. Nhấn **Thêm mới** (New). Hệ thống đặt **Ngày chứng từ** = ngày hiện tại, **Kỳ** tự điền theo tháng của ngày chứng từ (định dạng MMyyyy); **Số chứng từ** hiển thị `<NEW>` và sẽ được hệ thống tự sinh khi lưu. (Nhấn **F3** tại ô Số chứng từ để mở/tra một phiếu cũ.)
2. Kiểm tra/điều chỉnh **Ngày chứng từ** — khi đổi ngày, **Kỳ** tự cập nhật theo tháng mới. Ngày phải thuộc kỳ đang mở.
3. Chọn **Loại tiền** và **Tỷ giá**. VND để tỷ giá 1; ngoại tệ nhập đúng tỷ giá — số tiền quy đổi được tính theo tỷ giá này.
4. Nhập **Diễn giải** (VN/EN/KR) mô tả nội dung nghiệp vụ.
5. Thêm từng dòng định khoản vào lưới (nút **Thêm dòng** trên lưới), với mỗi dòng:
   - Chọn **Tài khoản** (nhấn **F3** để tra danh mục tài khoản).
   - Chọn **Tài khoản đối ứng**.
   - Nhập **Số tiền (nguyên tệ)** — hệ thống tính **Số tiền quy đổi** theo tỷ giá.
   - Nếu tài khoản là công nợ (AR/AP): nhập **Mã khách hàng / nhà cung cấp** (F3) và thông tin **hóa đơn** (số, sêri, ngày).
   - Nếu tài khoản yêu cầu: nhập **Mã chi phí / Mã vụ việc / Mã lợi nhuận**.
6. Kiểm tra **tổng phát sinh**: tổng bên Nợ phải bằng tổng bên Có.
7. Nhấn **Lưu** (Save). Chứng từ lưu ở trạng thái **Chưa ghi sổ**; hệ thống tự sinh **Số chứng từ** chính thức.
8. Khi đã kiểm tra xong, nhấn **Ghi sổ** (Rlsed) để lên sổ cái. Cần sửa lại thì nhấn **Bỏ ghi sổ** (Unrelease).

### Lấy dữ liệu từ chứng từ mua (AP) vào GL

Thay vì nhập tay, có thể lấy các chứng từ nhập kho mua hàng chưa hạch toán để tạo bút toán:

1. Trên màn nhập, mở chức năng lấy nguồn AP và chọn khoảng thời gian.
2. Hệ thống liệt kê các chứng từ mua đủ điều kiện; chọn chứng từ cần đưa vào.
3. Các dòng định khoản và thông tin hóa đơn được nạp vào lưới (giữ liên kết số chứng từ mua gốc).
4. Kiểm tra, bổ sung diễn giải rồi **Lưu** và **Ghi sổ** như thường.

### Giải thích các trường

- **Thông tin chung (Header):**
  - Số chứng từ: mặc định `<NEW>`; hệ thống sinh khi lưu; F3 để tra/mở phiếu cũ. Không tự sinh lại số khi đang sửa phiếu đã có.
  - Ngày chứng từ / Kỳ: kỳ tự cập nhật theo tháng của ngày chứng từ.
  - Loại tiền / Tỷ giá: mặc định VND, tỷ giá 1.
  - Diễn giải VN / EN / KR.

- **Lưới chi tiết định khoản:**
  - Tài khoản / Tài khoản đối ứng: cặp tài khoản Nợ – Có của bút toán (F3 để tra danh mục tài khoản).
  - Số tiền (nguyên tệ) / Số tiền quy đổi: giá trị theo nguyên tệ và sau quy đổi VND theo tỷ giá.
  - Mã KH/NCC, Số hóa đơn, Số sêri, Ngày hóa đơn: bắt buộc khi tài khoản là công nợ hoặc có theo dõi thuế/hóa đơn.
  - Mã chi phí / Vụ việc / Lợi nhuận: nhập khi tài khoản được cấu hình yêu cầu (phục vụ báo cáo quản trị theo khoản mục).

### Nút chức năng (giao diện web)

- Trên thanh công cụ: **Thêm mới**, **Sao chép** (tạo phiếu mới từ phiếu hiện tại), **Xóa**, **Lưu**, **Ghi sổ** (Rlsed), **Bỏ ghi sổ** (Unrelease), **In**, **Xuất Excel**, **Đóng**.
- Trên lưới chi tiết: **Thêm dòng**, **Sửa dòng**, **Sao chép dòng**, **Xóa dòng**.
- Khi chứng từ đã **Ghi sổ**, hệ thống khóa sửa các trường/nút chỉnh sửa — phải Bỏ ghi sổ trước.

> **Hệ thống tự kiểm tra khi Lưu:**
> - **Kỳ** bắt buộc và **không được đóng**; **Ngày chứng từ** phải thuộc kỳ đó.
> - **Số chứng từ** bắt buộc, đúng quy tắc đánh số và **không trùng** trong cùng kỳ (loại GL).
> - Bắt buộc có **Loại tiền**, **Tỷ giá**, **Diễn giải** và **ít nhất một dòng** định khoản.
> - Mỗi dòng phải có **tài khoản tồn tại**; số tiền Nợ/Có **không âm**.
> - **Tổng Nợ phải bằng tổng Có** — cả theo nguyên tệ và theo số quy đổi; nếu lệch, hệ thống chặn lưu.

### Ghi sổ và Bỏ ghi sổ

- **Ghi sổ (Rlsed):** chuyển chứng từ sang trạng thái Đã ghi sổ; số liệu lên sổ cái và các báo cáo. Sau khi ghi sổ, chứng từ bị khóa sửa.
- **Bỏ ghi sổ (Unrelease):** đưa chứng từ về Chưa ghi sổ để sửa. **Không bỏ ghi sổ được nếu kỳ đã đóng** — phải mở lại kỳ trước.

> **Lưu ý:** Chức năng **Nhập từ Excel** không nằm trên màn chứng từ mà ở màn **Danh sách bút toán** (kèm **Tệp mẫu**). Khi import, có thể để số chứng từ `[Auto]` cho hệ thống tự sinh; các cột chính của file: Số CT, Ngày, Loại tiền, Tỷ giá, Tài khoản, Tài khoản đối ứng, Số tiền nguyên tệ, Số tiền quy đổi, đối tượng KH/NCC/nhân viên, hóa đơn, mã chi phí/vụ việc/lợi nhuận.
