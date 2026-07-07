# Location

**When to use:** Declare detailed locations within a warehouse (shelf, bin, area) linked to a specific Warehouse, used for warehouses that have location management enabled. Locations help pinpoint exactly where goods are stored/picked during receipt, issue, and warehouse transfer, and to track stock by location.

> _Screenshot: to be provided._

### Steps

1. Go to **Menu → Master data → Location**.
2. Click **New**.
3. Select the **Warehouse** from the list of warehouses you are allowed to access.
4. Enter the **Location code** (automatically capitalized) and description (Vietnamese, English).
5. Optionally check **Default location** and **Active**.
6. Click **Save**.
7. To **edit**: select a row in the list, adjust the description/status, and **Save**. The location code is locked when editing.
8. To **delete**: select the location, click **Delete**, and confirm. You should check that the location is no longer used in any voucher/inventory before deleting.

### Main fields

- **Warehouse:** required, select the warehouse containing this location.
- **Location code:** required, automatically capitalized, cannot be edited after saving. The code may be duplicated across different warehouses.
- **Description (VN/EN):** optional, the name/description of the location.
- **Default location:** optional. Each warehouse has only one default location; when a new default is set, the previous default location of the same warehouse is automatically changed to non-default.
- **Active:** optional, only active locations can be used when creating vouchers.

### Function buttons

- **New:** reset the form to enter a new location.
- **Save:** add or update the location.
- **Delete:** delete the selected location.

> **Note:** A location always belongs to a warehouse. Because a location code can be duplicated across different warehouses, be careful to select the correct Warehouse + Location pair when working. This list supports warehouse transfers and inventory vouchers with location management.
