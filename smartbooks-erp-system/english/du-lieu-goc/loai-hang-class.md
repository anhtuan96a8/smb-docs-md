# Class

**When to use:** Classify items by class and assign default posting accounts to items. A class is a sub-level classification that belongs to a Category: each class sits under a parent Category, and this is where the inventory account, cost of goods sold account, and revenue account are predefined so that, when declaring an item, you only need to select the class for the system to apply the correct posting configuration.

> _Screenshot: to be provided._

### Steps

1. Go to **Menu → Master data → Class**.
2. Click **New** and enter the **Class code**.
3. Select the parent **Category** using the lookup button (F3).
4. Select the three default accounts: **Inventory account**, **Cost of goods sold account**, **Revenue account** using the lookup button (F3).
5. Enter the Vietnamese and English name/description if needed.
6. Click **Save**.
7. To **edit**: select a row in the list (or re-enter an existing code), adjust the description/accounts, then **Save**. The class code is locked when editing.
8. To **delete**: select the class and click **Delete**. The system blocks deletion if the class is currently assigned to an item.

### Main fields

- **Class code:** primary key, required, cannot be edited after saving.
- **Category:** required, must be a Category that already exists in the list. Determines which classification branch the class belongs to.
- **Inventory account:** required, must be a valid account; used as the inventory posting account for items in this class.
- **Cost of goods sold account:** required, the posting account for cost of goods sold.
- **Revenue account:** required, the posting account for sales revenue.
- **Description (VN/EN):** optional, the name of the class.

### Function buttons

- **New:** reset the form to enter a new class.
- **Save:** add or update the class.
- **Delete:** delete the selected class (only when it is not assigned to any item).
- **Export Excel:** export the class list to an Excel file.

> **Note:** The relationship is Category (parent) → Class (child). The class is selected when declaring an item in the Item list, so that inventory receipt/issue and sales entries for the item automatically use the inventory, cost, and revenue accounts configured here.
