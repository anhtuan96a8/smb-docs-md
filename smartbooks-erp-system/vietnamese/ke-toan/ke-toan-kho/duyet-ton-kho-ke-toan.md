# Duyệt nghiệp vụ kho (Inventory Approval)

**Nghiệp vụ áp dụng:** Kế toán duyệt và hạch toán các chứng từ kho phát sinh ở phân hệ Kho/Sản xuất (nhập mua, xuất bán, xuất/nhập sản xuất, chuyển kho, điều chỉnh) vào sổ kế toán — gán tài khoản kho và tài khoản đối ứng, xử lý thuế (nhập khẩu, GTGT, TTĐB...) nếu có, rồi ghi sổ sang sổ cái (GL). Đây là cầu nối để giá trị nhập/xuất/tồn kho lên đúng tài khoản trên báo cáo tài chính.

<figure><img src="../../.gitbook/assets/ia-duyet-ton-kho-ke-toan.png" alt=""><figcaption></figcaption></figure>

### Các loại nghiệp vụ kho được duyệt

Màn hình lấy chứng từ nguồn từ phân hệ Kho/Sản xuất theo loại (TranType):

- **R1 – Nhập kho mua hàng**, **R2 – Nhập kho thành phẩm**, **R3/R4 – Nhập khác / nhập trả**.
- **S1 – Xuất NVL cho sản xuất**, **S2 – Xuất bán/giao hàng**, **S3 – Xuất khác**, **S4 – Xuất trả/gửi bán**.
- **TS – Chuyển kho** (khi lưu tách thành cặp Nhập/Xuất ở hai kho).
- **AJ – Điều chỉnh kho** (dùng tài khoản điều chỉnh riêng).

### Các bước duyệt và hạch toán

1. Nhấn **Thêm mới**. Kiểm tra **Ngày chứng từ**, **Kỳ** (thuộc kỳ đang mở).
2. Chọn **Loại nghiệp vụ (Movement Type / TranType)** cần duyệt; với các loại có đối tượng (R1/R4/S2/S4) chọn thêm **Đối tượng (KH/NCC)**, **Loại tiền**, **Tỷ giá**.
3. Nhấn **Chọn (Select)** để mở danh sách **phiếu kho nguồn** đủ điều kiện của loại đã chọn → chọn phiếu và các dòng chi tiết cần đưa vào.
   - Hệ thống **chặn chọn lẫn** khác đối tượng / khác loại tiền / khác tỷ giá / khác loại đơn (PoType).
   - Các dòng nguồn được **gộp theo mặt hàng / đơn giá / kho**; R1–R4 bù trừ nhập – trả; S2–S4 bù trừ bán – trả; TS thêm kho đến.
4. Với từng dòng, gán/kiểm tra **Tài khoản kho** và **Tài khoản đối ứng** (theo loại nghiệp vụ; **CDType** của mỗi dòng là bắt buộc).
5. Nếu là hàng mua (R1) có thuế: khai báo **thuế nhập khẩu / GTGT / TTĐB / chống bán phá giá** ở phần thuế; nhập tài khoản thuế và số tiền.
6. Kiểm tra tổng (số lượng, trị giá, tiền thuế) rồi nhấn **Lưu**.
7. Nhấn **Ghi sổ (Rlsed)** để đưa bút toán kho sang sổ cái. Cần sửa thì **Bỏ ghi sổ (Unrelease)**.

### Giải thích các trường

- **Thông tin chung:** Số chứng từ, Ngày, Kỳ, Loại nghiệp vụ (Movement Type), Đối tượng (KH/NCC), Loại tiền/Tỷ giá, Tài khoản, cờ **Hàng gửi bán (Consignment)**.
- **Lưới chi tiết:** Loại dòng (CDType), Mặt hàng, Kho (và Kho đến với chuyển kho), Số lượng, Trị giá, Tài khoản kho/đối ứng, liên kết phiếu kho nguồn.
- **Phần thuế:** loại thuế, thuế suất, tài khoản thuế, tiền thuế (áp dụng chủ yếu cho hàng nhập mua).

### Nút chức năng (giao diện web)

**Thêm mới**, **Lưu**, **Ghi sổ** (Rlsed), **Bỏ ghi sổ** (Unrelease), **Chọn/Tìm (Select/Search)** phiếu kho nguồn, **Xóa dòng**, **Phân bổ** (Allocation — chi phí kèm hàng mua), **In**, **Xuất Excel**, **Đóng**. Khi đã Ghi sổ, form bị khóa sửa.

> **Hệ thống tự kiểm tra khi Lưu:**
> - **Kỳ không đóng**; ngày chứng từ thuộc kỳ.
> - Bắt buộc có **Loại nghiệp vụ (Movement Type)**, ít nhất một dòng chi tiết, và mỗi dòng phải có **CDType**.
> - Với R1/R2/R3/R4/S2/S4 phải có **Tài khoản**; số lượng của R1/R4/S2/S4 **không âm**.
> - R1 có thuế: bắt buộc **tài khoản thuế** và số tiền thuế hợp lệ.
> - Chọn nguồn phải **cùng đối tượng, cùng loại tiền, cùng tỷ giá, cùng loại đơn**.

> **Lưu ý:**
> - **Chuyển kho (TS):** một dòng khi lưu tách thành cặp **Nhập/Xuất** ở kho đi và kho đến. **Hàng gửi bán (S2/S4):** có thể lưu dưới dạng chuyển kho và đổi kho gửi bán.
> - Kiểm tra tồn kho khi ghi: hệ thống có công tắc kiểm tra tồn âm (mặc định theo cấu hình store); nếu bật, phiếu làm âm tồn sẽ bị chặn.
> - Sau khi ghi sổ, giá trị nhập/xuất/tồn lên đúng tài khoản kho trên Bảng cân đối và các báo cáo. Đối chiếu chênh lệch bằng **Tiện ích → Đối chiếu kho – sổ cái**.

### Ánh xạ tài khoản

Mỗi dòng chứng từ kho được gán tối đa 5 loại tài khoản: **Tài khoản kho (InventoryAcct)**, **Giá vốn (COGSAcct)**, **Doanh thu (RevenueAcct)**, **Tài khoả