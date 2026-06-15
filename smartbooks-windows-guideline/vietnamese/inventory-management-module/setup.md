# 6.1 Thiết lập

### Danh sách danh mục

**Khi áp dụng:** Để phân loại vật liệu và hàng hóa theo các nhóm lớn (VD: Nguyên vật liệu, Thành phẩm, Hàng hoá, Dụng cụ/Khấu hao) nhằm quản lý tồn kho theo chức năng.

1. Nhấn **Thêm mới** để tạo một danh mục vật liệu.
2. Nhập **Mã** và **Tên danh mục**.
3. Nhấn **Lưu** để hoàn tất.

![](../.gitbook/assets/in-setup-01.png)

---

### Danh sách nhóm

**Khi áp dụng:** Trong mỗi danh mục, chi tiết hoá thành các nhóm con và chỉ định tài khoản kho, tài khoản chi phí sản xuất và tài khoản doanh thu mặc định cho nhóm. Khi tạo chứng từ kho, hệ thống tự động áp dụng các tài khoản này.

> **Ví dụ:** Đăng ký nhóm "Nguyên vật liệu chính" — tài khoản kho 1521, tài khoản chi phí sản xuất 6211, tài khoản doanh thu 5111.

1. Nhấn **Thêm mới** để tạo một nhóm vật liệu.
2. Nhập **Mã** và **Tên nhóm**.
3. Chọn **Danh mục vật liệu** đã khai báo.
4. Chọn **Tài khoản kho**, **Tài khoản chi phí sản xuất**, **Tài khoản doanh thu**.
5. Nhấn **Lưu** để hoàn tất.

![](../.gitbook/assets/in-setup-02.png)

---

### Danh sách kho

**Khi áp dụng:** Đăng ký vị trí lưu trữ vật liệu/hàng hoá trong công ty: kho nguyên vật liệu, kho thành phẩm, kho chi nhánh. Mã kho được sử dụng trong mọi chứng từ nhập xuất.

1. Nhấn **Thêm mới** để tạo một kho.
2. Nhập **Mã** và **Tên kho**.
3. Nhấn **Lưu** để hoàn tất.

![](../.gitbook/assets/in-setup-03.png)

---

### Mã hàng (Item Master)

**Khi áp dụng:** Đăng ký thông tin chi tiết cho mỗi vật liệu/hàng hoá: mã, tên, nhóm, kho mặc định, đơn vị tính, tài khoản kế toán. Đây là dữ liệu chủ cho mọi chứng từ và tính giá vốn.

> **Ví dụ:** Đăng ký vật liệu "Vải cotton 100%" — Mã VC100, Nhóm "Nguyên vật liệu chính", Kho "Kho nguyên vật liệu", Đơn vị "mét", Tài khoản kho 1521.

![](../.gitbook/assets/in-setup-04.png)

1. Nhấn **Thêm mới** để tạo một vật liệu.
2. Nhập **Mã vật liệu** và **Mô tả** (Tiếng Việt và tiếng Anh).
3. Trong tab **Thông tin chung**, chọn **Mã nhóm**, **Mã kho**, **Đơn vị tính**.
4. Trong tab **Thông tin kế toán**, khai báo tài khoản kho, chi phí sản xuất và doanh thu.
5. Nhấn **Lưu** để hoàn tất.

- **Thông tin chung:**
  - Mã / Mô tả (VN/EN)
  - Mã nhóm: Hệ thống tự động gán tài khoản mặc định của nhóm.
  - Mã kho: Kho mặc định lưu trữ.
  - Đơn vị tính: kg, mét, chiếc, bộ…
- **Thông tin kế toán:**
  - Tài khoản kho / Chi phí sản xuất / Doanh thu: Nếu để trống sẽ dùng tài khoản mặc định của nhóm.

> **Lưu ý:** Phải khai báo đầy đủ Mã hàng trước khi tạo chứng từ kho. Có thể nhập hàng loạt qua Excel.

---

### Danh sách đơn vị tính

**Khi áp dụng:** Đăng ký các đơn vị đo lường được sử dụng trong quản lý tồn kho: kg, mét, chiếc, bộ, thùng, lít…

1. Nhấn **Thêm mới**.
2. Nhập **Mã** và **Tên**.
3. Nhấn **Lưu**.

![](../.gitbook/assets/in-setup-05.png)

---

### Nhập số dư đầu kỳ

**Khi áp dụng:** Khi bắt đầu sử dụng phần mềm hoặc chuyển dữ liệu từ hệ thống cũ, nhập số dư tồn kho đầu kỳ (ngày cuối năm trước) để hệ thống có cơ sở tính giá xuất và đối chiếu.

> **Ví dụ:** Nhập số dư đầu kỳ cho kho nguyên vật liệu ngày 31/12/2025 — Vải cotton: 500 mét, giá trị 75.000.000 VND.

![](../.gitbook/assets/in-setup-06.png)

1. Nhập **Ngày đầu kỳ** (31/12 năm trước).
2. Nhấn **Tải dữ liệu** để tải danh sách vật liệu vào bảng.
3. Nhập số lượng và giá trị cho từng vật liệu.
4. Nhấn **Lưu** để lưu lại.

- **Điểm cần lưu ý:**
  - Số dư đầu kỳ phải trùng với số dư cuối kỳ trên sổ cái (TK 152/155/156).
  - Phải nhập trước khi tạo chứng từ nhập xuất trong kỳ.

> **Lưu ý:** Số dư đầu kỳ là cơ sở để hệ thống tính giá xuất (trung bình trọng số, FIFO…). Nhập sai sẽ ảnh hưởng đến chi phí bán hàng.
