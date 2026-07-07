# Bank Receipt

**When to use:** Record amounts received through a bank account (account 112): customer transfers, bank interest income, and loan proceeds received. The operation is the same as Cash Receipt, except the cash account is 112.

> **Business example:** _(Use real data from the screenshot once available.)_ Illustrative example: a customer transfer repaying a debt — Debit account 1121 / Credit account 131.

<figure><img src="../../.gitbook/assets/ca-phieu-thu-ngan-hang.png" alt=""><figcaption></figcaption></figure>

### Steps to enter a bank receipt voucher

1. Click **New**. The **Voucher date** = today, the **Period** is filled automatically; Voucher no. = `<NEW>`.
2. Select the appropriate **Bank account** (account 112).
3. Enter the **Payer** and **Receipt reason VN/EN/KR**.
4. **Collecting/settling a receivable:** click **View/Select** to open the list of **Accounts Receivable (AR) invoices** → select the invoice; the system loads the receipt lines.
5. **Direct receipt:** enter the detail lines (offsetting account, amount).
6. Check the **Total amount** then **Save** and **Post (Release)** (Rlsed).

- **Fields and grid:** same as Cash Receipt (see that page for the detail), differing only in that the **Cash account is 112**.
- **Function buttons (web):** New, Copy, Delete, Save, **Post (Release)**/**Unrelease**, **View/Select** (AR invoices), Print, Export Excel, Close.

> **System validations on Save:** same as Cash Receipt.

> **Note:** A bank receipt records a **Debit to account 112**. Select the correct bank account. A released voucher must be Unreleased before editing.
