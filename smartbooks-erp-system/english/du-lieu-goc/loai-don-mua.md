# Purchase Order Type

**When to use:** Declare purchase order types to classify purchasing transactions (for example standard purchase, import purchase, subcontracting). Each purchase order type is selected when creating a **purchase order**, helping group and report orders by purchasing purpose.

> _Screenshot: to be provided._

To declare a purchase order type:

1. Go to **Menu → Master data → Purchase Order Type**. The screen displays the list of declared purchase order types.
2. Click **New** to open the input window.
3. Enter the **Type code** (letters A–Z and digits 0–9 only; automatically capitalized by the system) and the **Name** of the purchase order type.
4. Also enter the **English name**, **Korean name**, and **Note** if needed.
5. Turn on **Active** to make this type available when creating orders; turn on **Default** if you want it used as the pre-selected type.
6. Click **Save**.

### Explanation of main fields

- **Type code:** The identifier of the purchase order type, required, letters and digits only, uppercase. This is an identifying key, so it should not be changed after orders have been created.
- **Name:** The Vietnamese name of the purchase order type, required.
- **English name / Korean name:** The display name by language, optional.
- **Active:** Only active types are shown for selection on order-entry screens. Optional.
- **Default:** The type pre-selected when creating a new order. Only one type can be set as default; turning it on for one row automatically clears the default on the others. Optional.
- **Note:** Additional explanation, optional.

### Function buttons

- **New:** Create a new purchase order type.
- **View:** Open the selected row to view its details.
- **Edit:** Open the selected row to edit its information.
- **Copy:** Create a new row based on an existing one (a new code must be entered).
- **Delete:** Delete the selected row.
- **Delete multiple:** Delete the rows that have been ticked.
- **Save:** Save the information in the input window.
- **Export Excel:** Export the existing list to an Excel file.

### Note

> A purchase order type cannot be deleted or have its code changed once a purchase order uses it; the system will block the action.

> At this organization, purchase order types correspond to the **goods receipt transaction types (codes starting with R)** — comprising 4 groups: **R1** (purchase receipt), **R2** (receipt from production), **R3** (other receipt), **R4** (return to vendor). For the detailed list of each code (R101–R113, R201, R301–R305, R401–R402), see **Master data → Movement Type**.
