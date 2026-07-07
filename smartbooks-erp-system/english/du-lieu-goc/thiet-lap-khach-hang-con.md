# Sub-customer setup

**When to use:** Declare the relationship between the paying customer (parent) and the receiving customer (child). Use this when one customer pays but delivery is made to multiple receiving points. This setup determines whether the sub-customer is copied when creating a delivery note (S2) from a sales order.

> _Screenshot: to be provided._

To set up sub-customers:

1. Go to **Menu → Master data → Sub-customer setup**.
2. Click **New**.
3. Select the **Sub-customer** (F3) — the receiving point.
4. Select the **Paying customer** (F3) — the parent customer responsible for payment.
5. Enter a **Note** if needed, turn on **Active status**, and click **Save**.

### Explanation of the main fields

- **Sub-customer:** the receiving point belonging to the paying customer; selected via F3, required. When editing, this field cannot be changed.
- **Sub-customer name:** filled in automatically according to the selected sub-customer code (read-only).
- **Paying customer:** the parent customer responsible for payment; selected via F3, required. When editing, this field cannot be changed.
- **Paying customer name:** filled in automatically according to the selected parent customer code (read-only).
- **Note:** additional description of the parent–child relationship (optional).
- **Active status:** only active sub-customers can be applied when creating an order.

### Function buttons

- **New:** opens the form to declare a new parent–child relationship.
- **Edit:** edits the note/status of a row (the parent and sub-customer codes cannot be changed).
- **Delete:** deletes a relationship row (with confirmation).
- **Save:** records the setup.
- **Export:** exports the list to Excel.
- **F3:** opens the customer list to look up and select for the sub-customer or paying customer field.

### Note

> The paying customer and the sub-customer must be different; the system does not allow declaring two identical codes on the same row.

> The parent–child relationship must be set up **before** creating a sales order so that the delivery note, packing, and printing go to the correct sub-customer.

> **Cross-module link:** When creating a delivery note (S2) from a sales order, the system copies the paying customer and sub-customer according to this setup.
