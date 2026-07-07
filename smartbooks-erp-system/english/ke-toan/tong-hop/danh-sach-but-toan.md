# Journal Transactions List

**When to use:** View, search, and manage the list of journal transaction vouchers already created; this is where you reopen a voucher to view/edit or perform batch operations.

<figure><img src="../../.gitbook/assets/gl-danh-sach-but-toan.png" alt=""><figcaption></figcaption></figure>

To use the journal transactions list:

1. Go to **Menu → Accounting → Journal Transactions List**.
2. Set the filter conditions: date range / period, voucher number, status (Not posted / Posted).
3. Click **Reload** to display the list.
4. Select one voucher to open for view/edit, or select several for batch operations (post, print, export).

- **Key columns:** Voucher number, Date, Description, Total amount, Status.
- **Function buttons (web UI):** Reload, Open/Edit, Delete, Print, Export Excel; **Template file** (download the Excel template) and **Import** (import vouchers from Excel) — the journal import function is on this list screen.

- **Importing journal entries from Excel:**
  - Click **Template file** to download the correctly structured Excel file, and fill in the entry data.
  - Click **Import** to read the file and load it into the system; you may leave the voucher number as `[Auto]` for the system to auto-generate the number.
  - After import, the voucher is in Not-posted status and must be posted separately.

> **Note:** Only vouchers in Not-posted status can be edited/deleted. A posted voucher must be Unreleased before adjustment.
