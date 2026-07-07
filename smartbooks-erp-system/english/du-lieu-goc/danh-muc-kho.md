# Site list (Site)

**When to use:** Declare the warehouses (sites) in the system. Each site is a storage unit used in every receipt, issue, transfer, and inventory voucher. A site can also be linked to a plant to distinguish where goods are stored.

> _Screenshot: to be provided._

### Add, edit, delete

1. Go to **Menu → Master data → Site list**.
2. Click **New**, then enter the **Site code** and **Site name** (Vietnamese / English).
3. Select the **Plant** and **Site type**, and tick the management flags you need.
4. Click **Save** to record it.
5. To **edit**: select a row on the grid, the information is loaded into the form (the site code is locked and cannot be changed), edit it, then **Save**.
6. To **delete**: select the site to remove and click **Delete**.

### Main fields

- **Site code:** the site identifier key, required, automatically capitalized. Cannot be changed after saving.
- **Site name (VN/EN):** the display name of the site.
- **Plant:** select the plant the site belongs to; the system checks that the plant exists and is active.
- **Site type:** classify the site by a predefined list, selection required.
- **Location management:** enable if the site is divided into detailed storage locations (shelves, bins, zones).
- **Negative stock control:** enable to have the system block operations that would drive inventory negative.
- **Quality inspection flags (IQC / PQC / OQC):** mark whether the site participates in incoming / in-process / outgoing quality inspection steps.

### Function buttons

- **New:** reset the form to declare a new site.
- **Save:** record a new site or update the site being edited.
- **Delete:** delete the selected site.
- **Export Excel:** export the site list to an Excel file.

> **Note:** A site that has generated vouchers (receipts, issues, inventory) cannot be deleted. If location management is enabled, additional setup is required on the Storage location screen.
