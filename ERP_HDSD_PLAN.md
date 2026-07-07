# Kế hoạch viết HDSD cho smartbooks-erp-system

> Lập ngày 2026-07-06. Căn cứ: `menu.registry.json` (BackEnd `SmartBookWebVer2`) + đối chiếu bộ chuẩn `smartbooks-windows-guideline`.

---

## 1. Hiện trạng — khoảng cách tài liệu

**Nguồn sự thật (menu.registry.json):** hệ ERP có **12 phân hệ / 343 màn hình (route)**.

| # | Phân hệ | Mã module | Số màn hình | Đã có HDSD? |
|---|---------|-----------|-------------|-------------|
| 1 | Accounting (Kế toán) | KT | 109 | ❌ Chưa |
| 2 | Accounting Reports (Book) | ACCTBOOK | 35 | ❌ Chưa |
| 3 | Master Data (Danh mục) | SI | 32 | ⚠️ Một phần (rải rác) |
| 4 | Customer Portal | CP | 28 | ❌ Chưa |
| 5 | Customer Portal (Book) | CPBOOK | 28 | ❌ Chưa |
| 6 | Sales Order (Bán hàng) | MFSO | 23 | ✅ Có (nông) |
| 7 | Inventory Management (Kho) | MFIN | 23 | ✅ Có (nông) |
| 8 | Purchase Order (Mua hàng) | MFPO | 21 | ✅ Có (nông) |
| 9 | Manufacturing (Sản xuất) | MF | 19 | ✅ Có (nông) |
| 10 | Setup Tools (Cài đặt) | ST | 14 | ⚠️ Một phần (login, đổi MK, thông tin cty) |
| 11 | Quality Control (KCS) | MFQC | 7 | ✅ Có (nông) |
| 12 | HR & Payroll Reports | HRREPORT | 4 | ❌ Chưa |

**Ước lượng độ phủ hiện tại:** ~30 trang tài liệu / 5–6 phân hệ được chạm tới → còn thiếu **6 phân hệ hoàn toàn** (KT, ACCTBOOK, CP, CPBOOK, HRREPORT, và phần lớn SI/ST).

**Các vấn đề chất lượng khác cần xử lý song song:**
1. **Nội dung nông** — trang ERP chỉ mô tả trường UI, thiếu "When to use" (bối cảnh nghiệp vụ), ví dụ nghiệp vụ, và quy trình từng-bước đánh số như bản windows-guideline.
2. **Cấu trúc thư mục lồng sai** — thư mục cộng dồn: `3` nằm trong `2`, `4` trong `3`, `5` trong `4`, `6` trong `5`, `7` trong `6`. Rất dễ vỡ link ảnh và điều hướng.
3. **Bản Korean trùng lặp** — tồn tại cả `korean/2/` lẫn `korean/2.-setup-tools/`.
4. **Thiếu trang top-level riêng** cho Hotkeys/Icons và System Settings (đang nhét trong README).

---

## 2. Nguyên tắc thiết kế (theo bộ chuẩn windows-guideline)

- **Mô hình "trang theo section", không phải "1 trang / 1 màn hình".** menu.registry đã gom route thành nhóm **Input / Process / Report** (một số phân hệ thêm Setup / Inquiry). Bám đúng nhóm này → mỗi phân hệ ~4–5 trang section thay vì hàng chục trang lẻ. Tổng quy mô: **~55–60 trang/ngôn ngữ** thay vì 343.
- **Người đọc là kế toán/nghiệp vụ**, không phải kỹ thuật (theo `ANTIGRAVITY_HDSD_PROMPT.md`).
- **Mỗi màn hình có:** callout *When to use* → *Ví dụ nghiệp vụ* → *quy trình từng bước đánh số* → *giải thích trường theo ý nghĩa nghiệp vụ* → *nút chức năng*.
- **Format Docsify:** H1 giữ nguyên tên trang, dùng H3 cho section, nested bullets; không dùng H2 cho nội dung.

---

## 3. Cấu trúc thư mục đề xuất (làm phẳng như windows)

```
smartbooks-erp-system/
  english/  (và vietnamese/, korean/)
    README.md               # giới thiệu 12 module
    SUMMARY.md              # mục lục phẳng
    login.md
    hotkeys.md              # tách từ README
    system-settings.md
    setup-tools/            # ST
    master-data/            # SI
    sales-order-module/     # MFSO  → setup/input/process/report
    purchase-order-module/  # MFPO
    manufacturing-module/   # MF
    quality-control-module/ # MFQC
    inventory-module/       # MFIN
    accounting-module/      # KT (lớn nhất — chia theo sub-group GL/AP/AR/...)
    accounting-reports/     # ACCTBOOK
    customer-portal/        # CP
    customer-portal-book/   # CPBOOK
    hr-payroll-reports/     # HRREPORT
```

Mỗi thư mục module chứa các file section: `setup-section.md`, `input-section.md`, `process-section.md`, `report-section.md` (đặt tên khớp windows-guideline để đồng bộ toàn dự án).

---

## 4. Danh sách file cần tạo (ước lượng theo phân hệ)

| Phân hệ | Số trang section dự kiến | Ghi chú |
|---------|--------------------------|---------|
| Top-level (login/hotkeys/system-settings/README/SUMMARY) | 5 | Viết lại + tách README |
| Setup Tools (ST) | 3–4 | Đổi MK, thông tin cty, phân quyền, cấu hình |
| Master Data (SI) | 3–4 | 32 màn hình danh mục → gom nhóm |
| Sales Order (MFSO) | 4 | Nâng cấp bản hiện có |
| Purchase Order (MFPO) | 4 | Nâng cấp |
| Manufacturing (MF) | 4 | Nâng cấp |
| Quality Control (MFQC) | 3 | Nâng cấp |
| Inventory (MFIN) | 4–5 | Nâng cấp |
| Accounting (KT) | 8–10 | Lớn nhất; chia theo sub-group (GL/AP/AR/CA/FA/…) |
| Accounting Reports (ACCTBOOK) | 3–4 | |
| Customer Portal (CP) | 3–4 | |
| Customer Portal Book (CPBOOK) | 3–4 | |
| HR & Payroll Reports | 2 | |
| **Tổng / ngôn ngữ** | **~55–60 trang** | ×3 ngôn ngữ (EN/VI/KR) nếu làm đủ |

---

## 5. Template mỗi trang section (mẫu bám windows-guideline)

```markdown
# <Số>.<Số> <Tên section>

### <Tên màn hình / chức năng>

**When to use:** <bối cảnh nghiệp vụ — khi nào dùng màn hình này, liên kết bước nào trong quy trình>

> **Ví dụ nghiệp vụ:** <một tình huống cụ thể, số chứng từ, số tiền...>

![](assets/<screenshot>.png)

Các bước thực hiện:
1. ...
2. ...

- **Header:** <giải thích từng trường theo ý nghĩa nghiệp vụ>
- **Lưới chi tiết:** ...
- **Nút chức năng:** ...
```

---

## 6. Nguồn dữ liệu để viết (đã xác minh trên FrontEnd)

FrontEnd Angular chứa sẵn **413 file `<màn hình>.logic.md`** + **132 file `.input.logic.md`** — mỗi màn hình một tài liệu. Vốn là tài liệu kỹ thuật migrate PrimeNG→DevExtreme, nhưng mô tả đầy đủ: route `/main/...`, **mọi trường / dropdown / nút / lưới**, luồng thao tác (tạo/sửa/Complete/ReOpen/Cancel), trạng thái, F3 lookup, in phiếu, import Excel, và mục *"logic nghiệp vụ cần giữ"*. Đây là nguyên liệu chính, đủ để suy ra HDSD mà không phải đọc thô .ts/.html.

**Độ phủ `.logic.md` theo phân hệ:**

| Phân hệ | Có logic.md? | Nguồn viết |
|---------|--------------|-----------|
| Accounting (KT) | ✅ 206 file | logic.md |
| Manufacturing (MF) | ✅ 32 (+34 input) | logic.md |
| Inventory (MFIN) | ✅ 53 (+53 input) | logic.md |
| Purchase (MFPO) | ✅ 21 (+21 input) | logic.md |
| Sales (MFSO) | ✅ 25 (+24 input) | logic.md |
| Quality Control (MFQC) | ✅ 15 | logic.md |
| Master Data (General/SI) | ✅ 47 | logic.md |
| Setup Tools (ST) | ✅ 12 | logic.md |
| Accounting Reports (ACCTBOOK) | ⚠️ 1 | đọc component trực tiếp |
| AcctReport | ❌ 0 | đọc component trực tiếp |
| Customer Portal (CP) | ❌ 0 | đọc component trực tiếp |
| Customer Portal Book (CPBOOK) | ❌ 0 | đọc component trực tiếp |
| HR & Payroll (HRREPORT) | ❌ 0 | đọc component trực tiếp |

→ 8 phân hệ vận hành/kế toán/danh mục có logic.md sẵn (viết nhanh, chính xác). 5 phân hệ báo cáo/portal phải đọc component (thường đơn giản hơn: chỉ filter + bảng kết quả).

## 7. Quy trình thực hiện cho từng trang

Với mỗi màn hình:
1. **Tra `menu.registry.json`** → lấy route, nhóm (Input/Process/Report), labelKey.
2. **Đọc `.logic.md` tương ứng** trong FrontEnd → trường, nút, luồng, trạng thái, nghiệp vụ. (Nếu không có: đọc `.component.html/.ts`.)
3. **Tham chiếu i18n** (`lang/EN|VN|KR`) để lấy đúng nhãn đa ngôn ngữ.
4. **Viết trang** theo template mục 5 (giọng nghiệp vụ, không kỹ thuật).
5. **Ảnh:** để placeholder + danh sách ảnh cần chụp (logic.md không có screenshot).
6. Cập nhật `SUMMARY.md`.

---

## 8. Thứ tự ưu tiên (chia giai đoạn)

- **Giai đoạn 0 — Nền:** sửa cấu trúc thư mục, xóa korean trùng, tách hotkeys/system-settings khỏi README, dựng khung SUMMARY 12 module.
- **Giai đoạn 1 — Nâng cấp 5 phân hệ đã có** (MFSO, MFPO, MF, MFQC, MFIN) lên độ sâu chuẩn windows. Rủi ro thấp, thấy kết quả ngay.
- **Giai đoạn 2 — Viết mới phân hệ nghiệp vụ cốt lõi:** Master Data (SI), Setup Tools (ST).
- **Giai đoạn 3 — Kế toán:** Accounting (KT, 109 màn hình — lớn nhất) + Accounting Reports (ACCTBOOK).
- **Giai đoạn 4 — Còn lại:** Customer Portal (CP/CPBOOK), HR & Payroll Reports.
- **Giai đoạn 5 — Nhân bản ngôn ngữ:** dịch/đồng bộ EN → VI → KR.

---

## 9. Việc cần bạn quyết trước khi bắt tay

- ✅ ~~Cấp quyền FrontEnd~~ — đã có, đã xác minh nguồn `.logic.md`.
1. **Phạm vi đợt này:** làm sâu 5 phân hệ đã có, hay viết cả các phân hệ còn thiếu?
2. **Ngôn ngữ ưu tiên:** English trước, Vietnamese trước, hay cả 3 song song?
3. **Cấu trúc:** làm phẳng thư mục theo windows-guideline, hay giữ nguyên để tránh vỡ link GitBook cũ?
```
