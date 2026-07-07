# Access Rights by Form (Access Rights Form)

**When to use:** Grant detailed rights down to each screen/form and report for each user, including show, add, view, edit, delete, print, export, upload, and download rights. This is the most detailed permission layer in the system.

> _Screenshot: to be provided._

The screen consists of a user selection box and a table listing the forms/reports together with the permission columns.

To grant form access rights:

1. Go to **Menu → Setup Tools → Access Rights by Form**.
2. Press **F3** (or the search icon) at the user box to select the **user** to grant rights to. The system loads the form list and the user's current permission status.
3. Tick/untick the rights for each form. You can tick an entire column (column header) to apply one type of right to all displayed forms.
4. Click **Save**.

### Permission columns

- **Show:** Allows the form to appear in the user's menu.
- **Add / View / Edit / Delete:** Basic operation rights on the form's documents.
- **Print / Export:** Rights to print and export data (for example to Excel).
- **Upload / Download:** Rights to attach and download files if the form supports it.

### Function buttons (web)

- **Select user (F3):** Open the user list to select the target of the rights.
- **Tick entire column:** Turn a type of right on/off for all displayed forms.
- **Save:** Records all of the user's rights. Requires update permission.

> **Note:** Grant minimal rights — only open the forms and operations the user actually needs for their role. The Add/Edit/Delete/Print/Export buttons on operational screens are displayed according to the rights granted here. On Save, the system deletes all of the user's previous rights and rewrites them from the current table, so the full status of all rows must be sent. Saving form rights simultaneously updates the **module access rights** according to the forms enabled for display.
