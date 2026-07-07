# Issue type (Issue Type)

**When to use:** Declare the receipt/issue voucher types linked to a transaction group and posting accounts. The types declared here are used when creating receipt/issue slips that record revenue and cost of goods sold.

> _Screenshot: to be provided._

To declare an issue type:

1. Go to **Menu → Master data → Issue type**. The screen displays the list of declared types.
2. Click **New**. The system automatically suggests a new **Type code** (which you can change).
3. Select the **Transaction group** (one of the codes S1–S4 or R1–R4) and the **Direction** (N = receipt or X = issue).
4. Enter the **Name** and **English name**.
5. Assign the **Revenue accounts** and **COGS accounts** by pressing **F3** in the account field and selecting an account from the list.
6. Set the **Default**, **Apply price**, and **Active** flags if needed, then click **Save**.

### Explanation of main fields

- **Type code:** The identifier of the voucher type, required. The system may suggest a code automatically when adding a new one.
- **Transaction group:** The standard warehouse transaction group this type belongs to (S1–S4 for issue, R1–R4 for receipt), required.
- **Direction (Type):** Determines whether it is a receipt (**N**) or an issue (**X**), according to the selected transaction group.
- **Name:** The Vietnamese name of the voucher type, required.
- **English name:** The English display name, optional.
- **Revenue accounts (2 accounts):** The accounts for recording revenue when posting vouchers of this type, optional depending on the transaction.
- **COGS accounts (2 accounts):** The accounts for recording the corresponding cost of goods sold, optional depending on the transaction.
- **Default / Apply price / Active:** Transaction flags controlling whether the type is pre-selected, applies pricing, and is available. Optional.

### Function buttons

- **New:** Create a new type and auto-suggest a code.
- **Save:** Save the information being entered (add new or update the selected row).
- **Delete:** Delete the selected type by code.
- **F3 (in the account field):** Open the account list to select.
- **Export Excel:** Export the existing list to an Excel file.

### Note

> The issue group (direction X) corresponds to transaction groups **S1–S4**; the receipt group (direction N) corresponds to **R1–R4**. The revenue and COGS accounts declared here are used when posting the corresponding vouchers.

> The specific list of type codes is declared by the organization according to its transaction-classification needs (not pre-fixed). To view the full catalog of standard receipt/issue/transfer transactions, see **Master data → Movement Type**.
