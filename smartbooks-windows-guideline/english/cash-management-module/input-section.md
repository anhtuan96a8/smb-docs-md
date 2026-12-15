# 4.2 Input Section

### Payment Voucher (Cash Payment / Bank Payment)

**Applicable operation:** Recording cash disbursements from the fund or bank payments: supplier payments, salary payments, material purchases, advance payments, advance settlements. The system has two separate screens:
  - **Cash Payment:** Disbursement from the cash fund (Account 111).
  - **Bank Payment:** Disbursement through bank account (Account 112).

> **Business example:** Payment voucher PC26/040025 dated 29/04/2026 — cash payment to LLVK CO., LTD for dormitory food purchase per Invoice 00003076, amount 2,664,000 VND — Debit Account 3311 / Credit Account 1111.

![](../.gitbook/assets/ca-input-01.png)

To enter a payment voucher, the user proceeds as follows:

1. Click **Add New** to create a new payment voucher, or press **F3** at the **Reference Number** to search for an existing voucher.
2. Enter the **Voucher Date**, verify the **Accounting Period** and **Voucher Number**.
3. Select the **Processing Method**. It is recommended to keep Hold while the voucher is pending review, and switch to Released once approved for posting.
4. Select the appropriate **Cash Account**: 111 for cash payment, 112 for bank payment.
5. Enter the **Recipient**, **Address**, and **Payment Reason VN / EN / KR**.
6. If paying to settle AP payables, press **F3** at **Payable** to link the original voucher. The voucher picker has a **Take description from voucher** check box (ticked by default): when ticked, the **Payment Reason** is taken from the description of the selected invoice; when unticked, the payment reason already entered on the voucher is kept. The recipient is still taken from the vendor of the invoice. The choice is remembered while the screen stays open.

![](../.gitbook/assets/ca-input-f3-desc-01.png)

7. Enter detail lines: offset account, amount, invoice/tax information, employee code or customer/vendor code as needed for tracking.
8. Verify the **Total Amount** and click **Save**; then print the payment voucher or post to ledger as per the process.

- **General Information (Header):**
  - Reference Number: Defaults to `<NEW>` when adding new; press **F3** to search for existing vouchers.
  - Voucher Date / Accounting Period / Voucher Number: The system automatically displays based on the current date and configuration rules.
  - Recipient / Address: Enter the name and address of the receiving entity/individual.
  - Cash Account / Currency / Exchange Rate: Select the cash/bank account and currency type (default VND).
  - Designated Exchange Rate: Leave blank for the system to automatically calculate the disbursement rate; check if you want to manually enter a specific rate.
  - Payable / Original Voucher: Press **F3** to link with the related AP voucher.
  - Payment Reason VN / EN / KR: Enter the payment description in each language.

- **Detail Grid:**
  - Offset Account / Description: Enter the offset account and description for each journal entry line.
  - Tax Rate / Tax Amount: Select the tax % — the system automatically calculates the tax amount for each line.
  - Invoice No. / Serial No. / Invoice Template / Invoice Date: Enter VAT invoice information for the tax schedule.
  - Employee Code / Customer Code / Vendor Code: Enter related employee, customer, or vendor codes.

- **Function Buttons:**
  - Previous / Next: Navigate to adjacent vouchers.
  - Export Grid / Data Entry: Export data to Excel or import from external files.
  - Template File: Export an Excel template for entering detail data before importing.
  - Print Voucher: Print or export to PDF using a template.
  - Save / Copy / Add New / Delete / Close: Standard operations.

- **Operational Notes:**
  - For cash payments, the cash account must be Account 111; for bank payments, use Account 112 corresponding to the actual bank account.
  - When linking AP vouchers, enter the correct vendor and payment amount so that payable balances decrease against the correct invoice.
  - If a payment line includes VAT, enter the tax code and invoice information for the input tax schedule.
  - For payable/receivable accounts, enter the corresponding customer/vendor code; for management accounts, enter the complete cost center/project/profit code as required by the system.
  - Released vouchers are posted vouchers; to modify, unpost or create an adjustment voucher following the control process.

- **Warning for cash purchases from 5 million:**

  Purchases of goods and services from **5,000,000 VND** (including VAT) paid in cash are not eligible for input VAT deduction. When a cash payment voucher is saved, the software adds up the amounts of the **same vendor on the same purchase date** (including other cash payment vouchers already saved); if the total is 5,000,000 VND or more, it asks before saving.

  > **Example:** On 08/12/2026, payment voucher PC26/120004 paid 2,500,000 VND to CÔNG TY TNHH THƯƠNG MẠI MẪU (Dr 331). On the same day, another payment of 3,000,000 VND is made to the same vendor. The day's total is 5,500,000 VND, so when you press **Save** the software shows a warning listing the vendor, purchase date, total amount and the vouchers included.

![](../.gitbook/assets/ca-input-cash5m-02.png)

![](../.gitbook/assets/ca-input-cash5m-01.png)

  - Choose **Yes**: the voucher is saved.
  - Choose **No**: return to the voucher to edit; nothing is saved. Consider paying by bank transfer instead.
  - Only lines paying payables (331), input VAT lines (133) or lines with a tax amount are counted. Enter the vendor code and invoice date on the line so the software adds up correctly: a line with an invoice date is counted by invoice date, otherwise by payment date; a line without a vendor code is counted by **Receiver**.
  - This is only a warning, not a block. Saved vouchers over 5 million are still listed in **Other Functions > Period-end Check**, check **Cash payments from 5 million**, so you can review them before filing the tax return.

> **System Validations on Save:**
> - Voucher number is required, the last 4 characters must be numeric and must not duplicate within the same period.
> - Voucher date must fall within the correct accounting period and the period must not be closed.
> - Cash account, currency, and exchange rate are mandatory; exchange rate must be greater than 0.
> - At least one detail line is required; offset account must be valid within the cash module.
> - Line amounts must not be negative.
> - If tax amount exists and tax tracking is enabled, the detail line must have a tax code.
> - If the account requires an entity code or allocation code, the system will require entry before saving.

> **Note:** After saving, the payment voucher is in Hold status. Switch to Released to post to the General Ledger (GL), or use **Release Multiple Vouchers** for batch posting.

---

### Receipt Voucher (Cash Receipt / Bank Receipt)

**Applicable operation:** Recording cash received from customers or other income sources: sales receipts, advance recovery, bank interest income. The system has two separate screens:
  - **Cash Receipt:** Receipt into the cash fund (Account 111).
  - **Bank Receipt:** Receipt through bank account (Account 112).

> **Business example:** Receipt voucher PT26/010001 dated 14/01/2026 — cash receipt from I.T.C VIETNAM JOINT STOCK COMPANY payment per Invoice 283, amount 896,400 VND — Debit Account 1111 / Credit Account 1311.

![](../.gitbook/assets/ca-input-02.png)

To enter a receipt voucher, the user proceeds as follows:

1. Click **Add New** to create a new receipt voucher, or press **F3** at the **Reference Number** to search for an existing voucher.
2. Enter the **Voucher Date**, verify the **Accounting Period** and **Voucher Number**.
3. Select the **Processing Method**. It is recommended to keep Hold while the voucher is pending reconciliation, and switch to Released once the cash receipt is confirmed.
4. Select the appropriate **Cash Account**: 111 for cash receipt, 112 for bank receipt.
5. Enter the **Payer**, **Address**, and **Receipt Reason VN / EN / KR**.
6. If receiving payment for an AR invoice, press **F3** at **Receivable** to link the original voucher. The voucher picker has a **Take description from voucher** check box (ticked by default): when unticked, the receipt reason already entered on the voucher is kept.
7. Enter detail lines: offset account, amount, invoice/tax information, employee code or customer/vendor code as needed for tracking.
8. Verify the **Total Amount** and click **Save**; then print the receipt voucher or post to ledger as per the process.

- **General Information (Header):**
  - Reference Number: Defaults to `<NEW>` when adding new; press **F3** to search for existing vouchers.
  - Voucher Date / Accounting Period / Voucher Number: The system automatically displays based on the current date and configuration rules.
  - Payer / Address: Enter the name and address of the paying entity/individual.
  - Cash Account / Currency / Exchange Rate: Select the cash/bank account and currency type (default VND).
  - Receivable / Original Voucher: Press **F3** to link with the related AR voucher.
  - Receipt Reason VN / EN / KR: Enter the receipt description in each language.

- **Detail Grid:**
  - Offset Account / Description: Enter the offset account and description for each journal entry line.
  - Tax Rate / Tax Amount: Select the tax % — the system automatically calculates the tax amount for each line.
  - Invoice No. / Serial No. / Invoice Template / Invoice Date: Enter VAT invoice information for the tax schedule.
  - Employee Code / Customer Code / Vendor Code: Enter related employee, customer, or vendor codes.

- **Function Buttons:**
  - Previous / Next: Navigate to adjacent vouchers.
  - Export Grid / Data Entry: Export data to Excel or import from external files.
  - Template File: Export an Excel template for entering detail data before importing.
  - Print Voucher: Print or export to PDF using a template.
  - Save / Copy / Add New / Delete / Close: Standard operations.

- **Operational Notes:**
  - For cash receipts, the cash account must be Account 111; for bank receipts, use Account 112 corresponding to the actual bank account receiving funds.
  - When linking AR vouchers, the receipt amount must not exceed the outstanding receivable amount of the original voucher.
  - If a receipt line includes VAT, enter the tax code and invoice information for the correct tax schedule.
  - For payable/receivable accounts, enter the corresponding customer/vendor code; for management accounts, enter the complete cost center/project/profit code as required by the system.
  - Released vouchers are posted vouchers; to modify, unpost or create an adjustment voucher following the control process.

> **System Validations on Save:**
> - Voucher number is required, the last 4 characters must be numeric and must not duplicate within the same period.
> - Voucher date must fall within the correct accounting period and the period must not be closed.
> - Cash account, currency, and exchange rate are mandatory; exchange rate must be greater than 0.
> - At least one receipt line is required; offset account must be valid within the cash module.
> - Line amounts must not be negative.
> - If tax amount exists and tax tracking is enabled, the detail line must have a tax code.
> - When linking AR vouchers, the system validates that the receipt does not exceed the remaining receivable amount for each currency.
> - If the account requires an entity code or allocation code, the system will require entry before saving.

> **Note:** After saving, the receipt voucher is in Hold status. Switch to Released to post to the General Ledger (GL).

---

### Importing Receipt / Payment Detail Lines from Excel

**Applicable operation:** Quickly fill the detail lines of a receipt or payment voucher (cash and bank) from an Excel file instead of typing each line on the grid.

To import, the user proceeds as follows:

1. Select the **Currency** in the voucher header before importing.
2. Tick **Import**, click **Template File** to get the latest template, and fill in the detail lines.
3. Select the completed Excel file and click **Import**. The lines in the file replace all lines currently on the grid.
4. Check the grid and the total, then click **Save**.

- **New columns in the template:**

| Excel column | Meaning | Note |
|---|---|---|
| UOM | Unit of measure | |
| Quantity | Quantity | |
| Cury Unit Price | Unit price in original currency | If blank: Cury Amount divided by Quantity |
| Unit Price | Converted unit price | If blank: original-currency unit price × Cury Rate |
| Cost Center | Cost center code | |
| Job Center | Job code | |
| Profit Center | Profit center code | |

- **Operational Notes:**
  - The **Currency** comes from the voucher header, not from the Excel file. The exchange rate comes from the **Cury Rate** column in the file.
  - If **Description VN / EN / KR** is blank, the **Payment / Receipt Reason VN / EN / KR** of the voucher is used.
  - If **Amount** is blank, it is Cury Amount × Cury Rate.
  - If the tax amount columns are blank, the software calculates tax from the rate of the **Tax ID**.

---

### Checks When Importing Multiple Vouchers from Excel

**Applicable operation:** When importing receipt and payment vouchers in bulk on the **Excel Import** screen (module **CAR - Cash Receipt** / **CAP - Cash Payment**). The system checks every voucher number in the file before writing any line. For the import steps, see **Import Data from Excel** in System Settings.

- **Blocking errors (red):**
  - Posted voucher: a voucher number in the file matches a voucher that is already **Released**. Unpost that voucher before importing again.
  - Account, cash account, customer / vendor code, employee code or tax ID not found in the list; account is not a detail account; cash account is not 111 or 112. Correct the Excel file or the grid.

- **Warnings (yellow):**
  - The voucher is in **Hold** status: it can still be imported, and its existing data will be overwritten.
  - The month/year in the voucher number does not match the **Voucher Date**: check the number and date in the file.

- **Check order:**
  1. The system checks all voucher numbers in the file at once before importing.
  2. If any red line remains, no line is imported. If a voucher already has GL entries, clicking **Import Data** shows an error and stops; handle those entries first.
  3. If there are only yellow warnings, the import can continue.

- **Operational Notes:**
  - Read the **Error/Warning information** column for the reason on each line.
  - You can edit data directly on the grid (date, amount, account…) instead of correcting the Excel file and reading it again. After an edit, the system checks again and updates the colors and the warning column. The **Error/Warning information** column itself cannot be edited.
  - Imported vouchers are in **Hold** status and must be posted separately on the voucher screen or with **Release Multiple Vouchers**.
