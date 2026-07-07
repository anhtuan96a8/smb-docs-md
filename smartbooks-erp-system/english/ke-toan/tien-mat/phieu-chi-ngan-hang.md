# Bank Payment

**When to use:** Record payments through a bank account (account 112): wire transfers to pay vendors, bank charges, and money transfers. The operation is the same as Cash Payment, except the cash account is 112.

> **Business example:** _(Use real data from the screenshot once available.)_ Illustrative example: a bank transfer settling a vendor payable — Debit account 331 / Credit account 1121.

<figure><img src="../../.gitbook/assets/ca-phieu-chi-ngan-hang.png" alt=""><figcaption></figcaption></figure>

### Steps to enter a bank payment voucher

1. Click **New**. The **Voucher date** = today, the **Period** is filled automatically; Voucher no. = `<NEW>`.
2. Select the appropriate **Bank account** (account 112) (if the company has multiple accounts).
3. Enter the **Payee** and **Payment reason VN/EN/KR**.
4. **Settling a payable:** click **View/Select** to open the list of **Accounts Payable (AP) invoices** → select the invoice; the system loads the payment lines.
5. **Direct payment:** enter the detail lines (offsetting account, amount, invoice/tax information if any).
6. Check the **Total amount** then **Save** and **Post (Release)** (Rlsed).

- **Fields and grid:** same as Cash Payment (see that page for the detail of each field), differing only in that the **Cash account is 112**.
- **Function buttons (web):** New, Copy, Delete, Save, **Post (Release)**/**Unrelease**, **View/Select** (AP invoices), Print, Export Excel, Close.

> **System validations on Save:** same as Cash Payment (open period; account/currency/exchange rate required; a valid detail line present).

> **Note:** A bank payment records a **Credit to account 112**. Select the correct bank account. A released voucher must be Unreleased before editing.
