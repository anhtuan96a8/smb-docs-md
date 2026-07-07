# Operation list (Operation)

**When to use:** Declare the operations (also called job centers) in the production process. Operations are used when declaring BOMs, when creating production orders, and when tracking operation transfers, helping to report progress and output by each operation.

> _Screenshot: to be provided._

To declare an operation:

1. Go to **Menu → Master data → Operation list**.
2. Click **New**, then enter the **Operation code** and **Operation name**.
3. If it is an outsourced operation, set the **Operation type** to outsourced, then press **F3** (or the selection button) at the **Subcontractor** field to select a supplier; you can select multiple subcontractors.
4. Select the **Work center**, **Cost center**, and the **warehouses** (finished goods, defective goods, auto-issue warehouse) if needed using the **F3** key at each field.
5. Enter the **Operation sequence** and **Standard time** if managing by sequence, and mark **Active**.
6. Click **Save**.

### Main fields explained

- **Operation code:** the identifier key of the operation, must be unique and cannot be changed after saving (required).
- **Operation name:** the display name; you can also enter English and Korean names (the main name is required).
- **Operation sequence (No.):** the position in the production sequence, cannot be less than 0 (optional).
- **Operation type:** distinguishes between internal operations and outsourced operations (optional).
- **Subcontractor:** used only for outsourced operations; when the outsourced type is selected, at least one subcontractor is required.
- **Work center / Cost center:** attaches the operation to a machine/production team and the cost-bearing department, selected via F3 (optional).
- **Finished goods warehouse / defective goods warehouse / auto-issue warehouse:** the default warehouses generated when recording output at the operation, selected via F3 (optional).
- **Standard time:** the standard time to perform the operation (optional).
- **Active:** only active operations appear in the selection lists in BOMs, production orders, and reports (optional).

### Function buttons

- **New:** opens the entry screen for a new operation.
- **Copy:** creates a new operation based on an existing one (the code is left blank for re-entry).
- **Edit:** opens the selected operation for editing; the code cannot be changed.
- **Delete / Delete multiple rows:** deletes the selected operation or the ticked rows.
- **Save:** records the operation.
- **Export Excel:** exports the currently displayed operation list to Excel.

### Note

> The subcontractor field opens only when the operation type is outsourced; the system blocks saving if no subcontractor has been selected.

> Changing the default warehouse of an operation may affect the BOMs and production orders that reference that operation; you should check before editing.

> You should mark it inactive instead of deleting if the operation has already been used in a BOM or production order.
