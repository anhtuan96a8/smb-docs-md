# Posting account access rights (Account Access Rights)

**When to use:** Set, for each accounting account, whether that account is used as a master account or a detail account for each accounting module (General Ledger, Payables, Receivables, Cash, Assets, Inventory, etc.). This setup determines which accounts appear when a user looks up and selects an account while creating vouchers in the modules. This is not the chart of accounts screen.

> _Screenshot: to be provided._

To set up:

1. Go to **Menu → Master data → Account access rights**.
2. Select a row in the grid; the row information is loaded into the panel above.
3. Check/uncheck **Master account** and/or **Detail account** for the corresponding module.
4. Click **Save** to update the selected row.

### Explanation of the main fields

- **Module:** the accounting module code that the setup row applies to (read-only).
- **Account:** the accounting account code of the row (read-only). One account may have multiple rows, each corresponding to a module.
- **Description (VN/EN):** the account name, synchronized from the chart of accounts (read-only).
- **Master / detail (IsGA):** indicates whether the account is a master or detail account, taken from the chart of accounts (read-only).
- **Master account:** if enabled, the account can be selected in the master account fields of the module.
- **Detail account:** if enabled, the account can be selected in the detail account fields of the module.

### Function buttons

- **Save:** updates the master/detail flags for the selected row. A row must be selected before saving.
- **Set all as master:** turns on the master flag for all rows that are currently off.
- **Set all as detail:** turns on the detail flag for all rows that are currently off.
- **Update account list:** re-synchronizes the setup with the chart of accounts (creates rows for new accounts, removes rows for accounts that no longer exist).

### Note

> Only the two flags, master and detail, can be edited; the account and description fields are read-only because they come from the chart of accounts.

> This setup affects the account selection field on many voucher-entry screens. Changes should be considered carefully because the scope of impact is broader than an ordinary catalog screen.

> The "Set all" operations update all rows at once; you should check carefully before performing them.
