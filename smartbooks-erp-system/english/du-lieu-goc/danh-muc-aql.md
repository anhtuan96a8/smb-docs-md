# AQL list (AQL List)

**When to use:** Declare the Acceptable Quality Limit (AQL) by lot quantity range, used to determine the sample size to inspect and the accept/reject thresholds when creating quality inspection slips (IQC/PQC/OQC) in the Quality Control module.

> _Screenshot: to be provided._

To declare an AQL level:

1. Go to **Menu → Master data → AQL list**.
2. Click **New** to open the entry screen.
3. Enter the **AQL code** and **Name (VN)**; enter the quantity thresholds: **Quantity from**, **Quantity to**, **Quantity to inspect**, and **Accepted quantity**.
4. Select/enter the **AQL type** if your organization classifies by sampling standard.
5. Click **Save** to finish. You can click **Reload** to refresh the list on the grid.

### Main fields explained

- **AQL code:** the identifier of the AQL level, automatically capitalized and cannot be left blank. Once saved, the code cannot be changed in edit mode (required).
- **Name (VN):** the descriptive name of the AQL level in Vietnamese (required).
- **Name (EN) / Name (KR):** English and Korean names (optional).
- **Quantity from / Quantity to:** the lot quantity range to which this AQL level applies; must be different from 0 (required).
- **Quantity to inspect:** the number of samples to inspect within the lot range; must be different from 0 and cannot be greater than **Quantity to** (required).
- **Accepted quantity:** the minimum quantity that must pass in order to accept the lot (optional in the current configuration).
- **AQL type:** classifies the AQL level according to your organization's sampling standard (optional).

### Function buttons

- **New:** opens the entry screen for a new AQL level.
- **Edit:** opens the selected AQL level for editing (the code is locked).
- **Copy:** creates a new record based on an existing AQL level, keeping the quantity thresholds and requiring a new code.
- **Delete:** deletes an AQL level; a confirmation is shown before deletion.
- **Delete (selected):** deletes multiple AQL levels ticked on the grid.
- **Save:** saves the entered data.
- **Export Excel:** exports the AQL list to an Excel file.

### Note

> The AQL list is master data referenced when creating quality inspection slips; you should declare all quantity ranges in full so the system can determine the correct sample size to inspect. Ensure that **Quantity to inspect** does not exceed **Quantity to** and that the quantity ranges between levels do not overlap.
