# QD list (QD List)

**When to use:** Declare the quality decision list (Quality Decision) — the conclusions/dispositions applied to a lot after inspection (for example: accept, reject, re-inspect). This list is used as a selectable value when creating and concluding IQC/PQC/OQC quality inspection slips (KCS) in the Quality Control module.

> _Screenshot: to be provided._

To declare a quality decision:

1. Go to **Menu → Master data → QD list**.
2. Click **New** to open the entry screen.
3. Enter the **Decision code** and **Name (VN)**; also enter **Name (EN) / Name (KR)** if needed.
4. Enter a **Note** and toggle the **Active** status on/off.
5. Click **Save** to finish. You can click **Reload** to refresh the list.

### Main fields explained

- **Decision code:** the identifier of the quality decision, automatically capitalized and cannot be left blank. Once saved, the code cannot be changed in edit mode (required).
- **Name (VN):** the decision name in Vietnamese (required).
- **Name (EN):** the English name; the screen requires the English name to be entered on save.
- **Name (KR):** the Korean name (optional).
- **Note:** additional description for the decision (optional).
- **Active:** marks the decision as still valid; only active decisions appear in the related selection screens.

### Function buttons

- **New:** opens the entry screen for a new decision.
- **Edit:** opens the selected decision for editing (the code is locked).
- **Copy:** creates a new decision based on an existing record, requiring a new code.
- **Delete:** deletes a decision; a confirmation is shown before deletion.
- **Delete (selected):** deletes multiple decisions ticked on the grid.
- **Save:** saves the entered data.
- **Export Excel:** exports the decision list to an Excel file.

### Note

> The QD list is master data referenced when concluding quality inspection slips, so consider carefully before deleting a decision already used in documents. You should enter both **Name (VN)** and **Name (EN)** in full to avoid an error when saving.
