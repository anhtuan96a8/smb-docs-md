# Packing specification

**When to use:** Declare the packing specification for each item by customer and packing unit (quantity per carton, specification, packing level, etc.) to support packing, delivery, and label/barcode printing.

> _Screenshot: to be provided._

Each packing specification row is identified by a triplet: **Customer + Item + Packing unit**. For the same customer and item, only one row can be set as the default; when you set a row as the default, the remaining rows for that same customer and item are automatically changed to non-default.

### New

1. Go to **Menu → Master data → Packing specification**.
2. Click **New**.
3. Select the **Customer** (F3), select the **Item** (F3). When you leave the item field, the system automatically retrieves the item information and the base unit of measure.
4. Select the **Packing unit** and enter the specification parameters.
5. Click **Save**.

### Edit

1. Select the row to be edited in the list to load the information onto the form (the Customer/Item/Packing unit keys cannot be changed).
2. Adjust the specification parameters, click **Save**.

### Delete

1. Select the row to be deleted, click the delete button, and confirm.

### Main fields

- **Customer:** the customer to whom this specification applies (required).
- **Item:** the item for which the specification is declared (required).
- **Customer's item code/name:** the item code and name as referred to by the customer, used when printing labels for the customer.
- **Packing unit:** the unit used for packing, e.g. carton/box (required).
- **Base unit:** the base unit of measure of the item, retrieved automatically from the item.
- **Packing quantity:** the quantity of goods per packing unit.
- **Packing specification:** the specification/dimensions of the packing unit.
- **Inner quantity:** the quantity of the inner pack; an additional inner layer may exist.
- **Outer carton quantity / Outer carton specification:** the quantity and specification of the outermost carton.
- **Packing level:** the packing level/layer.
- **Component code, Supplier code/item code:** reference information used for labels.
- **Default:** marks the default specification for the customer + item.
- **Effective:** the in-use status of the specification.

### Function buttons

- **New / Save / Delete:** add, save, and delete specification rows.
- **Copy row:** duplicate a row to create a similar specification (you must change the Customer/Item/Packing unit keys before saving to avoid duplication).
- **Export Excel:** export the currently displayed specification list to an Excel file.

> **Note:** The Customer + Item + Packing unit triplet must not be duplicated; if duplicated, the system will report an error when saving.
