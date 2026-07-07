# Chi tiết hạch toán (All Journal Entry Detail — Inquiry)

**Nghiệp vụ áp dụng:** Truy vấn toàn bộ phát sinh hạch toán (bút toán Nợ/Có) từ mọi phân hệ trong một khoảng thời gian để kiểm tra, đối chiếu số liệu và lần về chứng từ gốc trước khi lên báo cáo hoặc khóa sổ. Đây là màn chỉ xem.

<figure><img src="../../.gitbook/assets/gl-chi-tiet-hach-toan.png" alt=""><figcaption></figcaption></figure>

### Các bước truy vấn

1. Vào **Menu → Kế toán → Chi tiết hạch toán**.
2. Nhập **Từ ngày / Đến ngày** (mặc định đầu tháng – cuối tháng hiện tại). Điều kiện: Từ ngày ≤ Đến ngày.
3. Nhấn **Xem (Preview)** để tải danh sách phát sinh lên lưới.
4. **Nhấp đúp** vào một dòng để mở về **chứng từ gốc** ở phân hệ phát sinh (bút toán GL, hóa đơn mua/bán AP/AR, phiếu thu/chi CA, chứng từ kho...). Với chứng từ đã ghi sổ, thao tác có thể yêu cầu bỏ ghi sổ trước khi vào sửa.
5. Nhấn **Xuất Excel** để kết xuất (hỗ trợ **nhiều sheet**) phục vụ đối chiếu.

### Giải thích các cột

- Ngày, Số chứng từ, Phân hệ nguồn (Module), Loại chứng từ (TranType).
- TK Nợ / TK Có, Số tiền (nguyên tệ / quy đổi), Diễn giải.
- Đối tượng (KH/NCC), thông tin hóa đơn nếu có.

### Nút chức năng (giao diện web)

**Xem (Preview)**, **Xuất Excel** (nhiều sheet), nhấp đúp để mở chứng từ gốc.

> **Lưu ý:**
> - Dữ liệu phản ánh số liệu **sau khi ghi sổ** (posting). Chứng từ chưa ghi sổ chưa xuất hiện đầy đủ.
> - Từ màn này có thể lần về chứng từ gốc ở nhiều phân hệ khác nhau — thuận tiện khi rà soát chênh lệch hoặc kiểm tra định khoản một nghiệp vụ cụ thể.
