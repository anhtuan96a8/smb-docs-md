# Sale Order Type

**When to use:** Declare sale order types to classify sales transactions. Each sale order type is selected when creating a **sales order**, helping group and report orders by sales purpose.

> _Screenshot: to be provided._

To declare a sale order type:

1. Go to **Menu → Master data → Sale Order Type**. The screen displays the list of declared sale order types.
2. Click **New** to open the input window.
3. Enter the **Type code** (letters A–Z and digits 0–9 only; automatically capitalized by the system) and the **Name** of the sale order type.
4. Also enter the **English name**, **Korean name**, and **Note** if needed.
5. Turn on **Active** to make this type available when creating orders; turn on **Default** if you want it used as the pre-selected type.
6. Click **Save**.

### Explanation of main fields

- **Type code:** The identifier of the sale order type, required, letters and digits only, uppercase. This is an identifying key, so it should not be changed after orders have been created.
- **Name:** The Vietnamese name of the sale order type, required.
- **English name / Korean name:** The display name by language, optional.
- **Active:** Only active types are shown for selection on order-entry screens. Optional.
- **Default:** The type pre-selected when creating a new order. Only one type can be set as default; turning it on for one row automatically clears the default on the others. Optional.
- **Note:** Additional explanation, optional.

### Function buttons

- **New:** Create a new sale order type.
- **Edit:** Open the selected row to edit its information.
- **Copy:** Create a new row based on an existing one (a new code must be entered).
- **Delete:** Delete the selected row.
- **Delete multiple:** Delete the rows that have been ticked.
- **Save:** Save the information in the input window.
- **Export Excel:** Export the existing list to an Excel file.

### Note

> A sale order type cannot be deleted or have its code changed once a sales order uses it; the system will block the action.

> At this organization, sale order types correspond to the **goods issue transaction types (codes starting with S)** — comprising 4 groups: **S1** (issue raw materials for production), **S2** (sales issue), **S3** (other issue), **S4** (sales returns). For the detailed list of each code (S101, S201–S205, S301–S306, S401–S402), see **Master data → Movement Type**.
