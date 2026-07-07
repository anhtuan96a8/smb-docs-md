# Khai báo nhà cung cấp HĐĐT (E-Invoice Service Provider)

**Nghiệp vụ áp dụng:** Khai báo nhà cung cấp (nhà phát hành) dịch vụ hóa đơn điện tử mà doanh nghiệp sử dụng — bước đầu tiên để kết nối SmartBooks với hệ thống phát hành HĐĐT. Sau khi có nhà cung cấp, mới khai báo được tài khoản kết nối, tài khoản người sử dụng và mẫu phát hành HĐĐT.

<figure><img src="../../.gitbook/assets/hddt-khai-bao-nha-cung-cap-hddt.png" alt=""><figcaption></figcaption></figure>

Để khai báo nhà cung cấp HĐĐT:

1. Vào **Menu → Kế toán → Hóa đơn điện tử → Khai báo nhà cung cấp HĐĐT**.
2. Nhấn **Thêm mới**.
3. Nhập **Tên** và **Mã nhà cung cấp** dịch vụ HĐĐT.
4. Nhập **đường dẫn dịch vụ (Portal Service Link)** — đường dẫn kết nối tới hệ thống của nhà cung cấp.
5. Nhấn **Lưu**.

### Giải thích trường chính

- **Mã nhà cung cấp:** Mã định danh nhà phát hành, bắt buộc, không trùng.
- **Tên nhà cung cấp:** Tên nhà cung cấp dịch vụ HĐĐT (Viettel, VNPT...), bắt buộc.
- **Đường dẫn dịch vụ (Portal Service Link):** Địa chỉ kết nối tới hệ thống nhà cung cấp, phải lấy đúng theo thông tin nhà cung cấp cấp. Bắt buộc.

### Các nút chức năng

- **F3 (tại mã nhà cung cấp):** Tra cứu nhà phát hành đã khai báo.
- **Thêm mới:** Tạo nhà cung cấp mới.
- **Lưu:** Ghi/cập nhật thông tin nhà cung cấp; hệ thống kiểm tra mã, tên và đường dẫn kết nối không được để trống.
- **Xóa:** Xóa nhà cung cấp chưa được sử dụng.

> **Lưu ý:** Đường dẫn kết nối phải lấy đúng từ nhà cung cấp dịch vụ HĐĐT. Không nên xóa nhà cung cấp đã gắn với tài khoản kết nối hoặc mẫu phát hành đang dùng, vì sẽ làm gián đoạn việc phát hành hóa đơn.

> **Áp dụng tại đơn vị:** Nhà cung cấp dịch vụ là **Viettel (S-Invoice)**. Khai báo Viettel làm nhà cung cấp HĐĐT, kèm đường dẫn kết nối do Viettel cấp, làm cơ sở để khai báo tài khoản kết nối và mẫu phát hành ở các bước tiếp theo.
