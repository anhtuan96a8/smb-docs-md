# OnHand Stock Setting

**When to use:** Configure which warehouses are included in the stock-on-hand list for each form/screen that uses stock data. Used to limit the scope of warehouses displayed when creating documents or viewing stock reports.

> _Screenshot: to be provided._

The screen consists of a form selection box, a user selection box, and a warehouse list table.

To configure stock settings:

1. Go to **Menu → Setup Tools → OnHand Stock Setting**.
2. Select the **Form** to configure from the list. The system loads the warehouses and their inclusion status.
3. Tick the **warehouses** to be included in the stock list of that form; you can use **Select all** / **Deselect all**.
4. Click **Save**.

### Main fields

- **Form:** The screen/report to which this stock configuration applies.
- **Warehouse:** The list of warehouses available to include.
- **Rights:** Tick to include the warehouse in the form's stock list.

### Function buttons (web)

- **Select form:** Select the screen to which the configuration applies.
- **Select all / Deselect all:** Turn all warehouses on/off.
- **Save:** Records the warehouse list for the form. Requires update permission.

> **Note:** The configuration is currently stored **by form**, determining the scope of warehouses displaying stock data on the corresponding screen. On Save, the system deletes all of the form's previous configuration and rewrites it from the current list, so the full status of all warehouses must be sent. Only users with update permission can perform these actions.
