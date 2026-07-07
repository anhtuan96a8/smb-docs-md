# Hóa đơn điện tử (E-Invoice)

Phân hệ Hóa đơn điện tử kết nối SmartBooks với nhà cung cấp dịch vụ hóa đơn điện tử để phát hành, quản lý và theo dõi hóa đơn đầu ra điện tử. Quy trình gồm: khai báo kết nối (nhà cung cấp, tài khoản, người dùng, ký hiệu/mẫu số), phát hành chứng từ bán hàng lên hóa đơn điện tử, phát hành hóa đơn và theo dõi/hủy.

### Cấu trúc sub-module

- **Khai báo:** Khai báo nhà cung cấp HĐĐT, Khai báo tài khoản kết nối, Khai báo tài khoản người dùng, Đăng ký ký hiệu/mẫu số hóa đơn.
- **Nhập liệu:** Danh sách hóa đơn điện tử, Phát hành chứng từ lên HĐĐT.
- **Xử lý:** Phát hành hóa đơn, Theo dõi hóa đơn điện tử.

### Quy trình tổng thể

1. Khai báo **kết nối** với nhà cung cấp dịch vụ HĐĐT (một lần): nhà cung cấp, tài khoản kết nối, tài khoản người dùng.
2. Đăng ký **ký hiệu và dải số** (thông báo phát hành) cho từng mẫu hóa đơn.
3. Từ chứng từ bán hàng/phải thu, **phát hành chứng từ lên HĐĐT** rồi **phát hành hóa đơn** gửi lên nhà cung cấp.
4. **Theo dõi** hóa đơn đã phát hành, xử lý hủy/điều chỉnh khi cần.

> **Nhà cung cấp dịch vụ:** Đơn vị sử dụng hóa đơn điện tử của **Viettel (S-Invoice / Viettel Invoice)**. Các bước khai báo kết nối và phát hành ở dưới áp dụng cho dịch vụ Viettel; thông tin tài khoản/khóa kết nối do Viettel cấp cho doanh nghiệp.

> **Lưu ý:** Ảnh minh họa chờ cung cấp.
