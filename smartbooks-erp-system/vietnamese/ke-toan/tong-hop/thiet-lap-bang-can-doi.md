# Thiết lập bảng cân đối (Setup Balance Sheet)

**Nghiệp vụ áp dụng:** Khai báo cấu trúc chỉ tiêu của Bảng cân đối kế toán (và các báo cáo tài chính liên quan) — ánh xạ tài khoản vào từng chỉ tiêu để hệ thống lên báo cáo tự động.

<figure><img src="../../.gitbook/assets/gl-thiet-lap-bang-can-doi.png" alt=""><figcaption></figcaption></figure>

### Cấu trúc phân cấp

Báo cáo được dựng theo 4 cấp, số liệu tài khoản được gom dần lên chỉ tiêu:

1. **Khai báo dòng báo cáo (Setup BS):** mỗi dòng có **Mã (Code)**, **Tên (VN/EN/KR)**, cờ **Dòng tổng (Total)**. (Khi lưu, hệ thống ghi lại toàn bộ bảng.)
2. **Gán tài khoản vào mã dòng (GL BS Description):** ánh xạ từng tài khoản vào một mã dòng báo cáo.
3. **Gộp lên cấp 2 (BS Code 2):** gom các mã dòng lên chỉ tiêu cấp 2, kèm **dấu cộng/trừ (AmtType +/−)**.
4. **Gộp lên cấp 1 (BS Code 1):** gom cấp 2 lên chỉ tiêu cấp 1, kèm dấu cộng/trừ và cờ **tổng cuối kỳ (EndTotal)**.

Như vậy chuỗi �