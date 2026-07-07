# Cash Payment

**When to use:** Record payments from the cash fund (account 111): vendor payments, salary payments, purchases of supplies, advances, and advance settlements. You can select an Accounts Payable (AP) invoice to auto-populate the payment content.

> **Business example:** _(Use real data from the screenshot once available.)_ Illustrative example: a cash payment settling a vendor invoice — Debit account 3311 / Credit account 1111, amount 2,664,000 VND.

<figure><img src="../../.gitbook/assets/ca-phieu-chi-tien-mat.png" alt=""><figcaption></figcaption></figure>

### Steps to enter a payment voucher

1. Click **New**. The system sets the **Voucher date** = today, **Period** = MMyyyy, **Currency** = VND, **Exchange rate** = 1, and automatically takes the default **Cash account** (account 111). The **Voucher no.** = `<NEW>` (F3 to look up an existing voucher).
2. Check the **Voucher date**, **Period** (must fall within an open period), and **Cash account** (111 — cash).
3. Enter the **Payee**, **Address**, and **Payment reason VN/EN/KR**.
4. **If paying a vendor payable:** click **View/Select** to open the list of **Accounts Payable (AP) invoices** by date range → select the invoice(s) to settle. The system loads the lines and the currency/exchange rate from the AP invoice into the payment voucher.
5. **If paying directly:** enter each detail line — **Offsetting account** (Debit side), **Amount**, invoice/tax information if any, and **Employee/Customer/Vendor code** for tracking.
6. Check the **Total amount** then click **Save**.
7. Click **Post (Release)** (Rlsed) once the payment is approved.

### Field explanations

- **General information (Header):**
  - Voucher no. / Date / Period.
  - Payee / Address.
  - Cash account (111) / Currency / Exchange rate.
  - Linked payable voucher: the selected AP invoice no. (when settling a payable).
  - Payment reason VN/EN/KR.
- **Detail grid:** Offsetting account, Line description, Amount, Tax rate/Tax amount (if any), Invoice no./Serial/Invoice date, Employee code / Customer code / Vendor, Cost/project/profit code.

### Function buttons (web interface)

**New**, **Copy**, **Delete**, **Save**, **Post (Release)** (Rlsed), **Unrelease**, **View/Select** (opens the list of AP invoices to settle), **Print payment voucher**, **Export Excel**, **Close**. Once Released, the form is locked against editing.

> **System validations on Save:**
> - Period not closed; the voucher date belongs to the correct period; the voucher no. is not duplicated.
> - Cash account, currency, exchange rate, and at least one valid detail line are required.
> - The account on the line must be valid; the amount must not be negative.

> **Note:** A cash payment records a **Credit to account 111**. When settling a selected AP invoice, the vendor payable balance (331) is reduced accordingly after posting. A released voucher must be **Unreleased** before editing. Payments through the bank use the **Bank Payment** screen.
