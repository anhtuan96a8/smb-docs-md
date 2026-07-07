# Danh mục tài khoản (Chart of Account)

**Nghiệp vụ áp dụng:** Khai báo hoặc chỉnh sửa hệ thống tài khoản kế toán của doanh nghiệp. Hệ thống đã cung cấp sẵn danh mục theo chế độ kế toán áp dụng và cho phép bổ sung tài khoản cấp 2, cấp 3... tùy đặc thù doanh nghiệp.

> **Ví dụ:** Cần thêm tài khoản 6421 — Chi phí bán hàng (lương nhân viên kinh doanh) dưới tài khoản cấp 1 là 642.

<figure><img src="../../.gitbook/assets/gl-danh-muc-tai-khoan.png" alt=""><figcaption></figcaption></figure>

Để khai báo tài khoản:

1. Vào **Menu → Kế toán → Danh mục tài khoản**.
2. Nhấn **Thêm mới**, nhập **Số hiệu tài khoản** và **Tên tài khoản** (hỗ trợ đa ngôn ngữ).
3. Chọn **Loại tài khoản** (Tài sản / Nợ phải trả / Doanh thu / Chi phí) và **Nhóm tài khoản** (Lớp tài khoản); chọn tài khoản cha nếu là tài khoản chi tiết, và loại tiền.
4. Tích các ô kiểm soát cần thiết (Mã chi phí / Vụ việc / Lợi nhuận / AR-AP) và đặt **Tình trạng** (AC/IN).
5. Nhấn **Lưu**.

- **Trường chính:**
  - Số hiệu tài khoản: mã tài khoản theo hệ thống tài khoản — hạn chế thay đổi sau khi đã phát sinh.
  - Tên tài khoản (VN/EN/KR).
  - Loại / Nhóm tài khoản: quyết định tính chất tài khoản và cách lên báo cáo tài chính.
  - Tài khoản cha / cấp: phân cấp tài khoản tổng hợp — chi tiết.

- **Ô chọn và tùy chọn quan trọng:**
  - **Mã chi phí:** khi tích, chứng từ phát sinh tài khoản này bắt buộc nhập mã chi phí (báo cáo chi phí theo khoản mục).
  - **Vụ việc:** khi tích, bắt buộc nhập mã vụ việc/công trình/dự án.
  - **Lợi nhuận:** khi tích, bắt buộc nhập mã lợi nhuận cho báo cáo quản trị.
  - **AR-AP:** dùng cho tài khoản công nợ phải thu/phải trả — khi tích, hệ thống yêu cầu mã khách hàng/nhà cung cấp và cho phép theo dõi/bù trừ công nợ.
  - **Tình trạng AC/IN:** AC là tài khoản đang dùng; IN là tài khoản ngừng dùng, không chọn trên chứng từ mới.

- **Các nút chức năng:** Thêm mới, Lưu, Sửa, Xóa, Sao chép, Xuất Excel; **F3** tại mã tài khoản để tra tài khoản đã khai báo.

> **Hệ thống tự kiểm tra khi Lưu:**
> - Mã và tên tài khoản không được để trống.
> - Tài khoản con phải nằm đúng cấp/tài khoản cha theo hệ thống tài khoản.

> **Lưu ý:** Không xóa được tài khoản đã phát sinh chứng từ; đổi bản chất tài khoản đã dùng sẽ ảnh hưởng sổ cái, công nợ và báo cáo tài chính. Các ô Mã chi phí/Vụ việc/Lợi nhuận/AR-AP quyết định hệ thống có bắt buộc nhập mã đối tượng khi định khoản hay không.
