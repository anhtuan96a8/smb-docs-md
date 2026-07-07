# Cost center (Cost Center)

**When to use:** Declare cost centers (departments) used to collect and track costs by department. A cost center is selected on the voucher line and linked to a production operation, serving as the basis for department-level cost reports in management.

> _Screenshot: to be provided._

To declare a cost center:

1. Go to **Menu → Master data → Cost center**.
2. Click **New**, enter the **Cost center code** and **Cost center name**.
3. In the **Cost group** field, press **F3** to open the list, then select a group by double-clicking or pressing Enter.
4. Click **Save**.

### Explanation of the main fields

- **Cost center code:** identification key, must be unique. When editing an existing center, the code is locked and cannot be changed (required).
- **Cost center name:** display name; you may also enter an English name and a Korean name. At least one of the name fields is required (required).
- **Cost group:** the classification group of the cost center, selected via F3. This is a required field; if left blank, the system reports an error on save (required).

### Function buttons

- **New:** opens entry for a new cost center, with the cursor placed in the code field.
- **Edit (select row):** select a row in the grid to load it into the form and update it; the code is locked.
- **Delete:** deletes the currently selected cost center (with confirmation before deletion).
- **Save:** records the cost center.
- **Export Excel:** exports the currently displayed list to Excel.

The screen supports shortcut keys: Ctrl+S to save, Ctrl+N to add new, Ctrl+D to delete.

### Note

> Cost group is required. It is best to select the group via F3 to pick up a valid existing code, avoiding manual entry of a non-existent code.

> Deleting a cost center that is used on vouchers or linked to an operation may affect department-level cost reports; you should check before deleting.
