# Minimum order quantity (MOQ)

**When to use:** Declare the minimum order quantity (MOQ) and lead time for each **Item + Supplier** pair, serving the Purchasing module. An item can have multiple suppliers; for each supplier, declare a separate minimum quantity, unit of measure, and lead time, and mark one supplier as the default.

> _Screenshot: to be provided._

### Steps

1. Go to **Menu → Master data → Minimum order quantity**.
2. Click **New** to open the entry window.
3. Select the **Supplier** and **Item** using the lookup button (F3). When an item is selected, the item's default unit of measure is pre-filled.
4. Enter the **Minimum order quantity**, **Leadtime**, select the **Unit of measure**, and check **Default supplier** if needed.
5. Click **Save**.
6. To **edit**: open the row to be edited, adjust the quantity/leadtime, then **Save**.
7. To **delete**: check one or more rows, then click **Delete**.

### Excel import/export

- **Download template:** get the template file to fill in data.
- **Import from Excel:** upload the Excel file; the system validates before saving. Suppliers and items must exist in the list, the Item + Supplier pair must not be duplicated in the file, and the unit of measure (if entered) must be valid for the item. If any error rows remain, saving the data is not allowed.
- **Export Excel:** export the MOQ list to an Excel file.

### Main fields

- **Item:** required, selected from the Item list.
- **Supplier:** required, selected from the Supplier list.
- **Minimum order quantity (MOQ):** the least quantity that must be ordered per purchase.
- **Unit of measure:** the unit applied to the quantity, must be valid for the item.
- **Leadtime:** the expected number of days for the supplier to deliver.
- **Default supplier:** marks the preferred supplier for the item.

### Function buttons

- **New / Save / Delete:** manage MOQ rows.
- **Download template / Import from Excel / Export Excel:** bulk data import/export.

> **Note:** MOQ is declared by the **Item + Supplier** pair (not by customer), used to control the minimum purchase quantity and reference the lead time when creating purchase orders.
