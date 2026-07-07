# Permission Setting

**When to use:** A consolidated screen that gathers three permission configuration groups and the approval route in one place, helping administrators set up quickly for each user: form/report rights, warehouse rights, and the approval route.

> _Screenshot: to be provided._

The screen is divided into three tabs.

### Form rights tab

1. Press **F3** to select the **user**. The system loads the form/report list together with the current rights, grouped by module.
2. Tick/untick rights for each form; you can tick an entire column or an entire module group.
3. Click **Save**. On Save, the system simultaneously re-syncs the user's module access rights according to the enabled forms.

### Warehouse rights tab

1. Press **F3** to select the **user**. The system loads the warehouse list and the allowed status.
2. Tick the allowed warehouses; you can tick an entire column.
3. Click **Save**.

### Approval tab

1. Switch to this tab to load the approval route list.
2. Click **New**, select the **document type to approve (Approval Item)**; the system suggests the next **approval level (Level)**.
3. Select one or more **approvers (Approver)** for that level, and set the **applicable status**.
4. Click **Save**. You can **Edit** or **Delete** an approval route.

### Function buttons (web)

- **Select user (F3):** Select the target of the rights configuration.
- **Tick entire column / entire group:** Quickly apply a type of right.
- **New / Edit / Delete (Approval tab):** Manage the approval route by level.
- **Save:** Records the configuration of the open tab. Requires the corresponding permission.

> **Note:** Saving form rights and warehouse rights is performed by deleting all of the user's previous rights and rewriting them entirely from the current table, so the full status of all rows must be kept. For the approval route, levels must be continuous by document type; the system only allows deleting the highest approval level of a document type. Only users with create/update/delete permission can perform these actions.
