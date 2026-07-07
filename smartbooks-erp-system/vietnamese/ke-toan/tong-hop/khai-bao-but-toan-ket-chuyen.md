# Khai báo bút toán kết chuyển (Closing Entry Declaration)

**Nghiệp vụ áp dụng:** Khai báo các bút toán kết chuyển cuối kỳ (ví dụ kết chuyển doanh thu, chi phí sang xác định kết quả kinh doanh 911, kết chuyển lãi/lỗ 911→421) để hệ thống tự sinh bút toán khi thực hiện kết chuyển.

<figure><img src="../../.gitbook/assets/gl-khai-bao-but-toan-ket-chuyen.png" alt=""><figcaption></figcaption></figure>

Để khai báo bút toán kết chuyển:

1. Vào **Menu → Kế toán → Khai báo bút toán kết chuyển**.
2. Nhấn **Thêm mới**, khai báo mỗi dòng kết chuyển gồm: **Tài khoản nguồn (From)**, **Tài khoản đích (To)**, **Dấu (AmtType +/−)** và **bước/thứ tự thực hiện (Step)**.
3. Nhấn **Lưu**.

- **Trường chính:** Mã kết chuyển, Tài khoản nguồn, Tài khoản đích, Dấu (+/−), Thứ tự (bước) thực hiện.

### Các cặp kết chuyển đang khai báo

| Từ TK | → Đến TK | Dấu | Bước | Nội dung |
|---|---|---|---|---|
| 5212 | 5112 | D | 1 | Kết chuyển giảm trừ doanh thu |
| 511 | 911 | C | 2 | Kết chuyển doanh thu bán hàng |
| 515 | 911 | C | 2 | Kết chuyển doanh thu tài chính |
| 621 | 1541 | D | 2 | Kết chuyển chi phí NVL trực tiếp |
| 622 | 1541 | D | 2 | Kết chuyển chi phí nhân công trực tiếp |
| 627 | 1541 | D | 2 | Kết chuyển chi phí sản xuất chung |
| 632 | 911 | D | 2 | Kết chuyển giá vốn hàng bán |
| 635 | 911 | D | 2 | Kết chuyển chi phí tài chính |
| 641 | 911 | D | 2 | Kết chuyển chi phí bán hàng |
| 642 | 911 | D | 2 | Kết chuyển chi phí quản lý |
| 711 | 911 | C | 2 | Kết chuyển thu nhập khác |
| 811 | 911 | D | 2 | Kết chuyển chi phí khác |
| 911 | 4212 | C | 3 | Kết chuyển xác định kết quả kinh doanh |

Hệ thống chạy kết chuyển theo đúng **thứ tự bước (Step)**: bước 1 trước, rồi bước 2 (doanh thu/chi phí về 911, chi phí sản xuất về 1541), cuối cùng bước 3 kết chuyển lãi/lỗ 911 → 4212.

> **Cấu hình theo đơn vị:** Bảng trên là cấu hình hiện tại; đơn vị điều chỉnh/bổ sung cặp tài khoản cho phù hợp chính sách kế toán.