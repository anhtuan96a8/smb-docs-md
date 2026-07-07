# Position List

**When to use:** Declare the position list (director, chief accountant, staff...) to assign to each employee in the Employee List. This is a shared base catalog that supports classifying and tracking personnel by job title.

<figure><img src="../../.gitbook/assets/ca-danh-muc-chuc-vu.png" alt=""><figcaption></figcaption></figure>

To declare a position:

1. Go to **Menu → Accounting → Cash → Position List**.
2. Click **New** to open a blank entry form.
3. Enter the **Position code** (the system auto-capitalizes the code), the **Vietnamese name**, and the **English name**.
4. Click **Save**.

To edit: select a row in the grid, the information loads into the form (the position code is locked and cannot be edited), adjust the name, then **Save**. To delete: select a row and click **Delete**.

### Main fields

- **Position code:** The primary key of the position, required, no duplicates. The system automatically converts it to uppercase when you leave the field.
- **Vietnamese name:** Required.
- **English name:** Required.

### Function buttons

- **New:** Open a blank form to enter a new position (requires create permission).
- **Save:** Record a new or updated position (requires update permission).
- **Delete:** Delete the selected position (requires delete permission).
- **Export Excel:** Export the displayed position list to an Excel file.

> **Note:** A position that is assigned to an employee cannot be deleted — the system reports that the position is in use. To delete it, you must first unassign the position from the related employees.

> **Cross-module link:** The position code is selected in the **Position** field when declaring an employee in the Employee List.
