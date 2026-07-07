# Phân quyền tài khoản hạch toán (Account Access Rights)

**Nghiệp vụ áp dụng:** Thiết lập, với từng tài khoản kế toán, việc tài khoản đó được dùng làm tài khoản tổng hợp (master) hay tài khoản chi tiết (detail) theo từng phân hệ kế toán (Sổ cái, Phải trả, Phải thu, Tiền, Tài sản, Kho...). Thiết lập này quyết định tài khoản nào hiện ra khi người dùng tra cứu chọn tài khoản lúc lập chứng từ ở các phân hệ. Đây không phải màn danh mục tài khoản.

> _Ảnh minh họa: chờ cung cấp._

Để thiết lập:

1. Vào **Menu → Dữ liệu gốc → Phân quyền tài khoản**.
2. Chọn một dòng trên lưới; thông tin dòng được đưa lên khung phía trên.
3. Tích/bỏ tích **Tài khoản tổng hợp** và/hoặc **Tài khoản chi tiết** cho phân hệ tương ứng.
4. Nhấn **Lưu** để cập nhật dòng đang chọn.

### Giải thích các trường chính

- **Phân hệ:** mã phân hệ kế toán mà dòng thiết lập áp dụng (chỉ đọc).
- **Tài khoản:** mã tài khoản kế toán của dòng (chỉ đọc). Một tài khoản có thể có nhiều dòng, mỗi dòng ứng với một phân hệ.
- **Diễn giải (VN/EN):** tên tài khoản, được đồng bộ từ danh mục tài khoản (chỉ đọc).
- **Tổng hợp / chi tiết (IsGA):** cho biết tài khoản là tài khoản tổng hợp hay chi tiết, lấy từ danh mục tài khoản (chỉ đọc).
- **Tài khoản tổng hợp (master):** nếu bật, tài khoản được phép chọn ở các ô tài khoản tổng hợp của phân hệ.
- **Tài khoản chi tiết (detail):** nếu bật, tài khoản được phép chọn ở các ô tài khoản chi tiết của phân hệ.

### Các nút chức năng

- **Lưu:** cập nhật cờ tổng hợp/chi tiết cho dòng đang chọn. Phải chọn một dòng trước khi lưu.
- **Đặt tất cả là tổng hợp:** bật cờ tổng hợp cho toàn bộ các dòng đang tắt.
- **Đặt tất cả là chi tiết:** bật cờ chi tiết cho toàn bộ các dòng đang tắt.
- **Cập nhật danh sách tài khoản:** đồng bộ lại thiết lập theo danh mục tài khoản (tạo dòng cho tài khoản mới, gỡ dòng của tài khoản không còn).

### Lưu ý

> Chỉ có thể sửa hai cờ tổng hợp và chi tiết; các trường tài khoản và diễn giải là chỉ đọc vì lấy từ danh mục tài khoản.

> Thiết lập này ảnh hưởng tới ô chọn tài khoản ở nhiều màn lập chứng từ. Thay đổi cần cân nhắc kỹ vì phạm vi tác động rộng hơn một màn danh mục thông thường.

> Các thao tác "Đặt tất cả" cập nhật đồng loạt toàn bộ dòng; nên kiểm tra kỹ trước khi thực hiện.
