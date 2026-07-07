# Chart of Account

**When to use:** Declare or edit the company's chart of accounts. The system provides a built-in chart per the applied accounting regime and allows adding level-2, level-3... accounts as required by the company's specifics.

> **Example:** You need to add account 6421 — Selling expenses (sales staff salaries) under the level-1 account 642.

<figure><img src="../../.gitbook/assets/gl-danh-muc-tai-khoan.png" alt=""><figcaption></figcaption></figure>

To declare an account:

1. Go to **Menu → Accounting → Chart of Account**.
2. Click **New**, enter the **Account number** and **Account name** (multi-language supported).
3. Select the **Account type** (Asset / Liability / Revenue / Expense) and the **Account group** (Account class); select the parent account if it is a detail account, and the currency.
4. Check the required control boxes (Cost code / Job / Profit / AR-AP) and set the **Status** (AC/IN).
5. Click **Save**.

- **Key fields:**
  - Account number: the account code per the chart of accounts — limit changes after transactions have occurred.
  - Account name (VN/EN/KR).
  - Account type / group: determines the account's nature and how it appears on the financial statements.
  - Parent account / level: the summary–detail account hierarchy.

- **Important check boxes and options:**
  - **Cost code:** when checked, a voucher involving this account must have a cost code entered (for cost reporting by item).
  - **Job:** when checked, a job/project/construction code must be entered.
  - **Profit:** when checked, a profit code must be entered for management reporting.
  - **AR-AP:** used for receivables/payables accounts — when checked, the system requires a customer/vendor code and enables tracking/offsetting of payables and receivables.
  - **Status AC/IN:** AC is an account in use; IN is a discontinued account, not selectable on new vouchers.

- **Function buttons:** New, Save, Edit, Delete, Copy, Export Excel; **F3** at the account code to look up declared accounts.

> **System validations on Save:**
> - The account code and name must not be blank.
> - A child account must sit at the correct level/parent account per the chart of accounts.

> **Note:** An account that has transactions cannot be deleted; changing the nature of an account already in use will affect the general ledger, payables/receivables, and financial statements. The Cost code/Job/Profit/AR-AP boxes determine whether the system requires an object code when recording entries.
