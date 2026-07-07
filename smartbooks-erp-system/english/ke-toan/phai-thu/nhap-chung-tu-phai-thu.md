# Enter AR Voucher (Sales Invoice)

**When to use:** Record invoices for selling goods and finished products or providing services to customers — record revenue, output VAT, and track Accounts Receivable (account 131). An e-invoice can be linked when issued through the E-invoice module.

> **Business example:** _(Use real data from the screenshot once available.)_ Illustrative example: a sales invoice — Debit account 131 / Credit account 511 (revenue) and Credit account 33311 (output VAT).

<figure><img src="../../.gitbook/assets/ar-nhap-chung-tu-phai-thu.png" alt=""><figcaption></figcaption></figure>

### Screen layout

A **General information** section (customer, invoice, receivable account, currency) plus the **Detail** tab (revenue lines, quantity, unit price, tax) and the **Tax detail** tab (output VAT table by line).

### Steps to enter a sales invoice

1. Click **New**. The **Voucher no.** = `<NEW>` (generated on save; F3 to look up an existing voucher). The **Voucher date** = today, and the **Period** is filled automatically.
2. Check the **Voucher date** and **Accounting period** (must fall within an open period).
3. Select the **Customer code** (F3). The system fills the **Customer name**, suggests the **Receivable account (131)**, **Currency**, and **Payment method**. If the customer does not yet exist, click **Add customer** to create one quickly.
4. Enter invoice information: **Invoice no.**, **Invoice date**, **Form**, **Serial**. If issued via e-invoice, press **F3** in the E-invoice field to select the related invoice.
5. Check the **Currency**, **Exchange rate** (VND = 1); enter the **Description VN/EN/KR**.
6. Enter each line on the **Detail** tab:
   - **Revenue account** (Credit side) — F3 to look up.
   - **Item/service code**, **Quantity**, **UoM**, **Unit price** → the system auto-calculates the **Amount**.
   - **Output VAT tax rate** → the system auto-calculates the **Tax amount**.
   - **Cost / project / profit code** (dimension) if needed for management reporting.
7. Check the **Tax detail** tab (invoice no., serial, tax rate, pre-tax value, tax amount).
8. Check the **Total before tax / Total tax / Total amount** then click **Save**.
9. Click **Post (Release)** (Rlsed) once complete.

### Field explanations

- **General information:** Voucher no., Date/Period, Customer code/name, Receivable account (131), E-invoice (F3), Invoice no./Invoice date/Form/Serial, Payment method, Currency/Exchange rate, Description VN/EN/KR, Totals (before tax/tax/total amount — summed automatically).
- **Detail tab:** Revenue account, Item code, Quantity, UoM, Unit price, Amount, Tax rate, Tax amount, Cost/project/profit code.
- **Tax detail tab:** Invoice no., Serial, Invoice form, Invoice date, Tax rate, Pre-tax value, Tax amount.

> **How line tax is calculated:** Tax amount (original currency) = Tax rate × Amount ÷ 100; Tax amount (VND) = Tax amount in original currency × Exchange rate. Total = total amount + total tax.

### Function buttons (web interface)

**New**, **Copy**, **Delete**, **Save**, **Post (Release)** (Rlsed), **Unrelease**, **Add customer**, **Print**, **Export Excel**, **Close**. Shortcuts: **Ctrl+Shift+S** = Save, **Ctrl+Alt+N** = New. Once Released, the form/grid is locked against editing.

> **System validations on Save:**
> - Period not closed; the voucher date belongs to the correct period.
> - Required: customer code, currency, exchange rate, payment method, receivable account.
> - For a sales invoice, the **invoice no. and serial are required** to control duplicate invoices.
> - There must be at least one detail line; the revenue account on the line is valid; the amount/tax must not be negative.

> **Note:** When you **Post**, the system transfers the revenue/tax/receivable journal entries to the General Ledger (GL); if the invoice is linked to an e-invoice, electronic issuance is handled through the E-invoice module. A released voucher must be **Unreleased** before editing.

> **Cross-module link:** Most sales invoices can be transferred automatically from the Sales module (post output invoices) to AR.
