# Tax list (Tax List)

**When to use:** Declare tax rates (VAT) together with their corresponding input and output tax accounts, used when creating purchasing/sales vouchers and filing taxes.

> _Screenshot: to be provided._

Each tax is linked to a tax rate and two tax accounts: the output tax account (sales, for example 3331) and the input tax account (purchases, for example 133).

### New

1. Go to **Menu → Master data → Tax list**.
2. Click **New** (or Ctrl+N).
3. Enter the **Tax code**, **Name**, and **Tax rate (%)**.
4. Select the **Output tax account** and **Input tax account** using F3 (choose from the account list; the system fills in the account name automatically).
5. Click **Save** (or Ctrl+S).

### Edit

1. Select the row to edit to load its information into the form (the tax code is locked and cannot be changed).
2. Adjust the tax rate or tax accounts, then click **Save**.

### Delete

1. Select the row to delete, click **Delete** (or Ctrl+D) and confirm. A tax type that has already been used on a voucher cannot be deleted.

### Main fields

- **Tax code:** the tax type code (required).
- **Vietnamese name / English name:** description of the tax type; at least one of the two must be entered (required).
- **Tax rate (%):** the tax rate, cannot be negative (required).
- **Output tax account:** the account for posting output tax on sales, for example 3331 (required).
- **Input tax account:** the account for posting input tax on purchases, for example 133.
- **Tax type:** classification of the tax type (optional).

### Function buttons

- **New / Save / Delete:** add, save, and delete a tax type.
- **F3 in the account field:** open the account list to select the tax account.
- **Export Excel:** export the currently displayed tax list to an Excel file.

> **Note:** The tax rate and the input/output tax accounts must be declared correctly according to regulations so that the system posts and files taxes accurately.
