# BOM version (BOM Version)

**When to use:** Manage the versions of the bill of materials (BOM). A BOM version is selected when declaring a BOM, when creating a production order, and in the BOM list, helping to distinguish the different BOM sets of the same product.

> _Screenshot: to be provided._

To declare a BOM version:

1. Go to **Menu → Master data → BOM version**.
2. Click **New**, enter the **Version code** and **Version name**.
3. Enter an English name, a Korean name, and a **Note** if needed, and mark it **Effective**.
4. Click **Save**.

### Explanation of the main fields

- **Version code:** the version identification key, must be unique. The system automatically normalizes it to uppercase and removes extra whitespace on save (required).
- **Version name:** the display name of the version; you may also enter an English name and a Korean name (the main name is required).
- **Note:** additional description of the version (optional).
- **Effective:** only effective versions appear in the selection list in the BOM, production order, and BOM list (optional).

### Function buttons

- **New:** opens the screen to enter a new version.
- **Copy:** creates a new version based on an existing version (leave the code blank to re-enter it).
- **Edit:** opens the selected version for editing; the code cannot be changed.
- **Delete / Delete multiple rows:** deletes the selected version or the ticked rows.
- **Save:** records the BOM version.
- **Export Excel:** exports the list of versions to Excel; if rows are selected, only the selected rows are exported.

### Note

> A version that has been used in a BOM cannot be deleted. In this case the system blocks the deletion and reports an error; you should mark it as no longer effective instead of deleting it.

> The BOM version is a catalog used across multiple screens (BOM, BOM list, production order); changing the code of a version already in use may affect the data that references it.
