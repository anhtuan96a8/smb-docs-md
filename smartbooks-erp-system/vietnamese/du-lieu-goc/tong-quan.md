# Phân hệ Dữ liệu gốc (Master Data)

Phân hệ Dữ liệu gốc quản lý toàn bộ danh mục nền tảng của hệ thống ERP: đối tác (khách hàng, nhà cung cấp), hàng hóa/vật tư, đơn vị tính, thuế, tiền tệ, kho, công đoạn sản xuất, danh mục chất lượng và các loại chứng từ. Đây là dữ liệu dùng chung, được các phân hệ nghiệp vụ (Bán hàng, Mua hàng, Kho, Sản xuất, KCS) tham chiếu khi lập chứng từ.

### Vai trò

Dữ liệu gốc cần được khai báo **trước khi** bắt đầu nhập liệu nghiệp vụ. Ví dụ: phải có mã khách hàng thì mới lập được đơn đặt bán; phải có mã vật tư và đơn vị tính thì mới lập được phiếu kho. Việc khai báo chuẩn, thống nhất giúp dữ liệu xuyên suốt và báo cáo chính xác.

### Danh sách danh mục

Mỗi danh mục là một màn hình riêng (một file). Nhóm theo chủ đề để dễ tra:

- **Đối tác:** Danh mục khách hàng, Thiết lập khách hàng con, Danh mục nhà cung cấp.
- **Hàng hóa:** Danh mục vật tư, Loại hàng (Class), Nhóm phân loại hàng (Category), Nhóm mặt hàng, Đơn vị tính, Nhóm đơn vị tính, Số lượng đặt tối thiểu (MOQ), Quy cách đóng gói.
- **Tài chính & chứng từ:** Danh mục thuế, Danh mục tiền tệ, Điều khoản thanh toán, Trung tâm chi phí, Loại xuất/nhập kho, Loại đơn mua, Loại đơn bán, Loại xuất kho.
- **Kho & sản xuất:** Danh mục kho (Site), Vị trí lưu kho, Danh mục nhà máy, Danh mục công đoạn, Trung tâm làm việc, Ca làm việc, Phiên bản BOM.
- **Chất lượng:** Nhóm kiểm tra chất lượng, Danh mục lỗi, Danh mục AQL, Danh mục QD.
- **Khác:** Phân quyền tài khoản hạch toán, Thiết lập báo cáo.

### Thao tác chung với danh mục

Các màn hình danh mục có cách dùng tương tự:

1. Vào danh mục cần khai báo trong **Menu → Dữ liệu gốc**.
2. Nhấn **Thêm mới**, nhập mã và các thông tin bắt buộc, rồi **Lưu**.
3. Chọn một dòng để **Sửa** hoặc **Xóa** (nếu chưa phát sinh dữ liệu liên quan).
4. Dùng **Nhập từ Excel** (nếu có) để khai báo hàng loạt, **Xuất Excel** để kết xuất.

- **Phím tắt:** **F3** mở danh sách chọn tại các ô liên kết danh mục khác.

> **Lưu ý:** Mã danh mục (mã khách hàng, mã vật tư...) nên đặt theo quy tắc thống nhất và hạn chế thay đổi sau khi đã phát sinh chứng từ, vì mã được dùng để liên kết dữ liệu toàn hệ thống.
