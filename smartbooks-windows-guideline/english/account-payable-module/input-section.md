# 2.2 Input section

### Vendor invoice

**When to use:** When receiving purchase invoices for goods or services from vendors — record the purchase to track accounts payable (Account 331) and post expense/inventory accounts accordingly.

> **Business example:** Voucher AP26/050012 dated 10/05/2026 — invoice 00003240, serial 1C25TAJ from AJ RENTAL Co., Ltd. Photocopy rental for two Apeos 5570 machines in May 2026; AP account 33111; detail Dr 6427 total 5,800,000 VND, VAT 8% 464,000 VND, total payable 6,264,000 VND.

![](../.gitbook/assets/ap-input-01.png)

To enter a purchase invoice, proceed as follows:

1. Click **Add new** to create a new voucher; **Reference no.** shows `<NEW>` or a temporary number per configuration.
2. Enter **Voucher date**, verify **Accounting month** and **Voucher no.** for the invoice recognition period.
3. Select **Processing method**. Keep Hold when you need to review invoice, tax, or cost allocation before posting.
4. Select **Vendor code**; the system displays vendor name and suggests AP account, currency, and payment terms.
5. Enter **Invoice no.**, **Invoice date**, and **Invoice serial** exactly as on the VAT invoice received.
6. Verify **AP account**, **Payment term**, **Payment date**, **Currency**, and **Exchange rate**.
7. Enter **Description (VN / EN / KR)** summarizing the invoice content.
8. Enter each detail line: expense/inventory account, item if any, quantity, unit price, amount, tax rate, and tax amount.
9. Verify **Total tax**, **Total before tax**, and **Grand total**, then click **Save**.

- **Header information:**
  - Reference no.: Defaults to `<NEW>` for new entries; press **F3** to find existing vouchers.
  - Voucher date / Accounting month / Voucher no.: Auto-filled per current date and configuration rules.
  - Vendor code: Select vendor — system auto-fills AP account, currency, and default information.
  - Invoice no. / Invoice date / Invoice serial: Enter per input VAT invoice for VAT tracking and duplicate checks.
  - Payment term / Payment date: Enter terms and expected payment date for cash flow management.
  - Description (VN / EN / KR): Enter a brief transaction summary.

- **Detail grid:**
  - Account: Enter expense or inventory account on the debit side.
  - Item code / Qty / UOM / Unit price: Select goods, enter quantity and price — system calculates Amount.
  - Tax rate / Tax amount: Select input VAT % — system calculates tax per line.
  - Invoice no. / Serial / Form / Invoice date: Enter VAT invoice details for tax listing.
  - Vendor code (grid): Enter if the voucher combines multiple vendors.

- **Function buttons:**
  - Prev invoice / Next invoice: Navigate adjacent vouchers.
  - Add new vendor: Quickly add a new vendor on screen.
  - Export grid / Import: Export to Excel or import from external file.
  - Print voucher: Print or export PDF by template.
  - Save / Copy / Add new / Delete / Close: Standard operations.

- **Operational notes:**
  - For VAT invoices, enter invoice no., serial, invoice date, and tax code on detail lines so tax listing is correct.
  - When detail accounts require cost code, job code, or profit code, enter them before saving.
  - For fixed asset or prepaid expense accounts, the system may prompt additional asset/allocation setup.
  - Posted vouchers requiring changes must be unposted or adjusted per internal control procedures.

> **System validations on Save:**
> - Voucher no. is required; last 4 characters must be numeric and unique in the period.
> - Voucher date must fall in the accounting month and an open period.
> - Vendor code, currency, exchange rate > 0, payment terms, and valid AP account are required.
> - At least one description (VN/EN/KR) and one detail line are required.
> - Quantity, unit price, amount, and tax amount cannot be negative.
> - If VAT exists and tax tracking is enabled, detail lines must have a tax code.
> - System checks duplicate invoice no. by vendor/serial and duplicate invoices in the same period.
> - One AP invoice may use only one currency across detail lines.

> **Note:** You may save the invoice in Hold status for review, then post on this screen or use **Post multiple AP vouchers** for bulk posting.

---

### Import tax on vendor invoices

**When to use:** Purchase invoices for imported goods — calculate import duty, anti-dumping duty, special consumption tax, environmental protection tax, and import VAT per the customs declaration directly on the voucher.

> **Example:** Customs declaration no. 107000000001 dated 05/12/2026, imported from a foreign vendor, paid in USD. Booking exchange rate 25,900; customs exchange rate on the declaration 25,950.
>
> | Line | Goods | Value | Taxes on the declaration |
> |---|---|---|---|
> | 1 | Raw materials, 1,000 m2 × 3.55 USD (account 1521) | 3,550 USD | Import duty 5%, VAT 10% |
> | 2 | Raw materials, 500 m2 × 3.60 USD (account 1521) | 1,800 USD | Import duty 2,400,000 VND (per declaration), special consumption tax 10%, VAT 10% |
> | 3 | Machinery (account 2112) | 12,000 USD | VAT 10% |

![](../.gitbook/assets/ap-input-importtax-01.png)

To enter import taxes, proceed as follows:

1. On the **Details** tab, enter goods lines as on a normal invoice. On lines with import VAT, **leave Tax rate blank** (including the 0% code). Enter the **customs declaration number** as the line's invoice no. and the **declaration date** as its invoice date.

![](../.gitbook/assets/ap-input-importtax-03.png)
2. Open the **Import tax** tab and enter the **Customs exchange rate** if it differs from the voucher exchange rate.
3. Check the **Taxable value**. It defaults to amount × customs exchange rate and can be edited when freight or insurance must be added.
4. Enter **Import duty %** and **Special consumption %**, then select the **VAT code**. If there is anti-dumping duty or environmental protection tax, click the **Choose columns** icon at the top-left corner of the grid, tick the **Anti-dumping** / **Env. tax** group and click **OK** to show their columns.
5. If a tax amount on the declaration differs from the calculated amount, type over the tax cell. Typed cells turn **yellow** and are kept; click **Recalculate taxes** to discard typed amounts.
6. To view or change the tax accounts, or to see the foreign currency amounts, open **Choose columns** and tick the **Accounts** / **Foreign currency** group. The column layout is saved separately for each user.
7. Click **Save**, then post the voucher.

![](../.gitbook/assets/ap-input-importtax-02.png)

Journal entries on posting:

| Tax | Debit | Credit |
|---|---|---|
| Import duty | Account of the goods line (152, 156, 211…) | 3333 |
| Anti-dumping duty | Account of the goods line | 3339 or 3333 |
| Special consumption tax | Account of the goods line | 3332 |
| Environmental protection tax | Account of the goods line | 33381 |
| Import VAT | 1331 | 33312 |

- **How the software calculates:**
  - Taxable value = foreign-currency amount × customs exchange rate (can be edited when freight or insurance must be added).
  - Import duty, anti-dumping duty = taxable value × %.
  - Special consumption tax = (taxable value + import duty + anti-dumping duty) × %.
  - Environmental protection tax = tax per unit × quantity.
  - VAT = (taxable value + the taxes above) × % of the **VAT code**.

- **Result of the example:**

| Line | Taxable value | Import duty | Special consumption tax | Import VAT |
|---|---|---|---|---|
| 1 | 92,122,500 | 4,606,125 | 0 | 9,672,863 |
| 2 | 46,710,000 | 2,400,000 (typed, yellow) | 4,911,000 | 5,402,100 |
| 3 | 311,400,000 | 0 | 0 | 31,140,000 |
| **Total** | **450,232,500** | **7,006,125** | **4,911,000** | **46,214,963** |

  On posting, besides the invoice entry (Dr 1521: 138,565,000, Dr 2112: 310,800,000 / Cr 331: 449,365,000), the software also posts:
  - Dr 1521 / Cr 3333: 7,006,125
  - Dr 1521 / Cr 3332: 4,911,000
  - Dr 1331 / Cr 33312: 46,214,963

- **Import from Excel:** the vendor invoice template (tick **Import** at the bottom of the voucher, or use the Excel import screen of the AP module) has 19 extra tax columns at the end, with a blue background, all optional. Old templates without these columns still import as before.

| Column | Content |
|---|---|
| Customs Rate / Customs Value | Customs exchange rate / taxable value. If blank, the voucher exchange rate and amount × exchange rate are used |
| Import Tax Rate / Amount | Import duty % and amount |
| Anti-dumping Tax Rate / Amount | Anti-dumping duty % and amount |
| Excise Tax Rate / Amount | Special consumption tax % and amount |
| Env Tax Per Unit / Amount | Environmental protection tax per unit and tax amount |
| Import VAT ID / Rate / Amount | Import VAT code (must exist in the tax list), %, tax amount |
| Import Tax / Anti-dumping Tax / Excise Tax / Env Tax / Import VAT Account, VAT Deduction Account | Tax accounts. If blank, the default accounts are used (3333, 3339, 3332, 33381, 33312, 1331); must be detail accounts |

  - A tax amount cell with a number keeps exactly the number in the file (when you open the voucher it is yellow, like a typed amount); a blank cell is calculated from the %.
  - After importing, the voucher switches to the **Import tax** tab for you to check.
  - If the file has text in a number cell, a VAT code not in the list, a non-detail account…, the software reports the error for each line and does not create the voucher.

- **Operational notes:**
  - A line cannot have both a Tax rate on the Details tab and VAT on the Import tax tab — the software warns that VAT is entered twice and does not save. Remove the Tax rate on the Details tab, then save again.

![](../.gitbook/assets/ap-input-importtax-04.png)

  - Import VAT appears on the **Input VAT Declaration Schedule** after the voucher is posted: one row per goods line, with the declaration number as the invoice number.
  - Unposting the voucher also removes the import tax entries.
  - For goods received through an **Input raw material data** voucher, enter the taxes on the **Import tax** tab of that receipt voucher (the taxes are added to the receipt cost), not again on the invoice.

---

### Vendor payment

**When to use:** When recording payment to vendors — allocate payment amounts to open AP invoices and reduce accounts payable balance.

> **Business example:** Pay vendor "ABC" 50,000,000 VND, allocated to two open invoices: INV001 30,000,000 VND and INV002 20,000,000 VND — Dr 331 / Cr 112 to reduce payables.

To enter a payment voucher, proceed as follows:

1. Click **Add new** or press **F3** to select an existing payment.
2. Enter **Voucher date**, verify **Accounting month** and **Voucher no.**
3. Select **Vendor code** — the system loads open AP invoices for that vendor.
4. Select **Payment account**: use 111 for cash, 112 for bank transfer.
5. Select **Currency** and enter **Exchange rate** for foreign currency payments.
6. Enter allocated amount for each invoice on the detail grid.
7. Click **Save** to save in Hold status, or post when reconciliation is complete.

- **Header information:**
  - Reference no. / Voucher no.: Press **F3** to find existing payments; voucher no. tracks payments in the period.
  - Vendor code: Payee; select only when open invoices are confirmed.
  - Payment account: Cash or bank account used for payment.
  - Currency / Exchange rate: Used for conversion and FX difference if any.

- **Payment detail grid:**
  - Invoice/AP voucher no.: Select open invoice to pay.
  - Payment amount: Amount allocated to each invoice.
  - Remaining balance: Check balance after allocation.

- **Operational notes:**
  - Total allocated amount cannot exceed remaining balance per invoice.
  - For foreign currency payments, verify exchange rate because posting may record FX differences.
  - For advance offset, offset amount cannot exceed remaining advance balance.

> **System validations on Save:**
> - Accounting period, voucher no., processing method, vendor code, currency, and payment account are required.
> - Last 3 characters of voucher no. must be numeric.
> - Voucher date must fall in the accounting month.
> - At least one AP invoice/voucher is required on the detail grid.
> - Payment amount cannot be negative or exceed remaining balance at save time.
> - For advance offset, offset amount cannot exceed remaining advance balance.

> **Note:** Total allocated amount cannot exceed total open invoice balance.

---

### Vendor advance payment

**When to use:** When the company pays vendors in advance before receiving goods/services — record the advance to offset when paying invoices later.

> **Business example:** Advance 30,000,000 VND to vendor "XYZ" as deposit for raw materials — record vendor prepayment to offset when the invoice is received.

To enter an advance voucher, proceed as follows:

1. Click **Add new** to create a new advance voucher.
2. Enter **Voucher date**, verify **Accounting month** and **Voucher no.**
3. Select **Vendor code** receiving the advance.
4. Select **Currency**, enter **Exchange rate**, and choose appropriate AP/advance account.
5. Enter description and advance amount on detail lines.
6. Click **Save** in Hold status; post when approved.

- **Header information:**
  - Reference no. / Voucher no.: Manage advance vouchers in the period; press **F3** to find existing vouchers.
  - Vendor code: Vendor receiving the advance.
  - Currency / Exchange rate: Record original currency and converted amount.
  - Account: Vendor AP/advance account per company accounting policy.

- **Detail grid:**
  - Account: Offset or detail account tracking the advance.
  - Amount: Advance amount.
  - Description: Deposit/advance content for reconciliation when invoice arrives.

- **Operational notes:**
  - Track advances by vendor so invoice payment can offset the correct party.
  - Do not edit advance vouchers already used for offset; check offset amounts before adjusting.
  - For foreign currency, verify exchange rate on advance date to avoid AP balance discrepancies.

> **System validations on Save:**
> - Accounting period, voucher no., voucher type, processing method, vendor code, currency, and account are required.
> - Last 3 characters of voucher no. must be numeric.
> - Voucher date must fall in the accounting month.
> - Exchange rate must be greater than 0.
> - At least one detail line is required; line amount cannot be negative.
> - Voucher no. must be unique in the accounting period.

> **Note:** Advances are automatically offset when paying AP invoices for the same vendor.
