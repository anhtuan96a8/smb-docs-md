# Cash Receipt

**When to use:** Record cash amounts received (account 111): sales receipts, collecting customer receivables, recovering advances, and other receipts. You can select an Accounts Receivable (AR) invoice to auto-populate the receipt content.

> **Business example:** _(Use real data from the screenshot once available.)_ Illustrative example: a cash receipt for a customer repaying a debt — Debit account 1111 / Credit account 131.

<figure><img src="../../.gitbook/assets/ca-phieu-thu-tien-mat.png" alt=""><figcaption></figcaption></figure>

### Steps to enter a receipt voucher

1. Click **New**. The system sets the **Voucher date** = today, **Period** = MMyyyy, **Currency** = VND, **Exchange rate** = 1, and automatically takes the default **Cash account** (account 111). Voucher no. = `<NEW>`.
2. Check the **Voucher date**, **Period**, and **Cash account** (111).
3. Enter the **Payer** and **Receipt reason VN/EN/KR**.
4. **If collecting/settling a customer receivable:** click **View/Select** to open the list of **Accounts Receivable (AR) invoices** by date range → select the invoice(s) to collect. The system loads the lines and the currency/exchange rate from the AR invoice.
5. **If collecting directly:** enter each detail line — **Offsetting account** (revenue/payable-receivable), **Amount**, invoice information if any, and **Customer/Employee code**.
6. Check the **Total amount** then click **Save**, followed by **Post (Release)** (Rlsed).

### Field explanations

- **General information (Header):** Voucher no., Date/Period, Payer, Cash account (111)/Currency/Exchange rate, Linked receivable voucher (when collecting a receivable), Receipt reason VN/EN/KR.
- **Detail grid:** Offsetting account, Line description, Amount, Invoice no./Serial/Invoice date (if any), Customer / employee code, Cost/project/profit code.

### Function buttons (web interface)

**New**, **Copy**, **Delete**, **Save**, **Post (Release)** (Rlsed), **Unrelease**, **View/Select** (opens the list of AR invoices to collect), **Print receipt voucher**, **Export Excel**, **Close**.

> **System validations on Save:** period not closed; cash account/currency/exchange rate required; at least one valid detail line; the amount must not be negative.

> **Note:** A cash receipt records a **Debit to account 111**. When collecting against a selected AR invoice, the receivable balance (131) is reduced accordingly after posting. Receipts through the bank use the **Bank Receipt** screen.
