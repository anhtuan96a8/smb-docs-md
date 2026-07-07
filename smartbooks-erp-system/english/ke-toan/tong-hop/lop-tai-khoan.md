# Account Class / Account Group (Account Class)

**When to use:** Declare account groups (3-digit code, usually following the level-1 account — group 1/2/3...) to classify and consolidate detailed accounts. Account groups provide classification data for the Chart of Accounts and support consolidation when generating ledgers/reports.

<figure><img src="../../.gitbook/assets/gl-lop-tai-khoan.png" alt=""><figcaption></figcaption></figure>

To declare an account group:

1. Go to **Menu → Accounting → General → Account Class** (Account Group catalog).
2. Click **New** to open a blank form.
3. Enter the **Group code** (exactly **3 digits**, for example 111, 331) and the **Group name** in all three languages **VN / EN / KR**.
4. Click **Save**.

To edit: select a row in the grid, the information loads into the form (the group code is locked), adjust the name, then **Save**. If you re-type an existing group code into the code field, the system automatically switches to edit mode for that row. To delete: select a row and click **Delete**.

### Columns

- **Group code:** The primary key, required, must be exactly 3 digits. Cannot be edited after creation.
- **Group name (VN):** The Vietnamese name, required.
- **Group name (EN):** The English name, required.
- **Group name (KR):** The Korean name, required.

### Function buttons

- **New:** Open a blank form to enter a new account group (requires create permission).
- **Save:** Record a new or updated group; the system checks that the code is exactly 3 characters and that all three names VN/EN/KR are provided (requires update permission).
- **Delete:** Delete the selected group (requires delete permission).

### Account group examples

111 Cash, 112 Bank deposits, 113 Cash in transit, 131 Trade receivables, 133 Deductible VAT, 141 Advances, 152 Raw materials, 153 Tools and supplies, 154 Work in progress, 155 Finished goods, 156 Merchandise, 157 Goods on consignment, 211 Tangible fixed assets, 213 Intangible fixed assets, 214 Depreciation of fixed assets, 331 Trade payables... (per the organization's chart of accounts).

> **Note:** You should declare account groups before declaring the Chart of Accounts. Be cautious when deleting a group referenced by detailed accounts, as it may leave accounts pointing to a deleted group.

> **Cross-module link:** The group code is selected in the **Account Group** column when declaring each account in the Chart of Accounts, and is used to consolidate groups when generating ledgers/reports.
