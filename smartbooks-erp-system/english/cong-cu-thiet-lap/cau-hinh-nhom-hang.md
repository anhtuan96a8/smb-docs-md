# Class Config

**When to use:** Configure the detailed accounting account set by the combination of **Item class + Warehouse + Inventory movement type**. This is the detailed override layer for the default account set, used during inventory approval and costing.

> _Screenshot: to be provided._

The screen consists of a configuration list, an add/copy dialog, and an Excel import function.

To configure an item class:

1. Go to **Menu → Setup Tools → Class Config**.
2. Click **New** (or **Copy row** from an existing configuration).
3. Select the combination of **Item class (Class)**, **Warehouse (Site)**, **Movement Type**.
4. Assign the corresponding **accounts** and tick the **Post to GL** flag if needed.
5. Click **Save**. You can also edit inline and **Save** each row.

### Main fields

- **Item class (Class) / Warehouse (Site) / Movement Type:** The key combination that identifies the configuration; these three fields must not be duplicated.
- **Inventory account (Inventory):** The inventory account.
- **COGS:** The cost of goods sold account.
- **Revenue:** The revenue account.
- **Semi-finished goods / WIP:** The work-in-progress cost account.
- **Temporary account (Temp):** The intermediary account.
- **Post to GL:** A flag indicating whether the entry is posted to the general ledger.

### Function buttons (web)

- **New / Copy row:** Create a new configuration. Requires create permission.
- **Edit (inline) / Save:** Edit and save each row. Requires update permission.
- **Delete / Delete multiple rows:** Delete one or more selected configurations. Requires delete permission.
- **Download template / Import Excel:** Download the template file and import configurations in bulk from Excel. The system validates the data before loading and only allows import when there are no errors.

### Import from Excel

The import file follows a template with configuration columns including description, item class, movement type, warehouse, and the accounts (inventory, COGS, revenue, WIP, temp) together with the Post to GL flag. The system checks: no duplicate combination of Item class + Warehouse + Movement Type (both within the file and against existing data); the movement type and the accounts must exist in the catalog.

> **Note:** This is the detailed override layer for the default account set declared in the Class master data, allowing accounts to be defined by each warehouse and each movement type. During inventory approval and costing, the system picks up accounts according to this configuration, so any error directly affects the accounting entries. On Save, the system checks that the key combination is not duplicated and that the accounts are valid. Only authorized users can perform these actions.
