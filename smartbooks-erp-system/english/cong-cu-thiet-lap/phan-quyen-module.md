# Access Rights by Module (Access Rights Module)

**When to use:** Grant each user access to which ERP modules. The menu only shows a module when the user has the corresponding right.

> _Screenshot: to be provided._

The screen consists of a user selection box and a table listing the modules together with an access-allowed column.

To grant module access rights:

1. Go to **Menu → Setup Tools → Access Rights by Module**.
2. Press **F3** at the user box and select the **user** to grant rights to. The system loads the module list and the current status.
3. Tick the **modules** allowed for the user. You can use **Select all** / **Deselect all**.
4. Click **Save**.

### Main fields

- **Module:** The list of system modules (for example Accounting, Inventory, Purchasing, Sales...).
- **Rights:** Tick to allow the user to access the corresponding module.

### Function buttons (web)

- **Select user (F3):** Open the user list to select the target of the rights.
- **Select all / Deselect all:** Turn rights on/off for all modules.
- **Save:** Records the list of allowed modules. Requires update permission.

> **Note:** This is the highest permission layer — turning off a module hides that entire module from the user's menu even if form rights inside it have been granted. Combine it with **Access Rights by Form** to control the detailed screens within each module. When saving form rights, the system also automatically re-syncs the module rights according to the forms enabled for display. On Save, the system deletes the user's previous module rights and rewrites them from the current table. Only users with update permission can perform these actions.
