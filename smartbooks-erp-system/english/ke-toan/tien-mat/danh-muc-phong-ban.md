# Department List

**When to use:** Declare the department/division list to assign to employees and to track costs and receipts/payments by division. This is a shared base catalog used across many modules.

<figure><img src="../../.gitbook/assets/ca-danh-muc-phong-ban.png" alt=""><figcaption></figcaption></figure>

To declare a department:

1. Go to **Menu → Accounting → Cash → Department List**.
2. Click **New** to open a blank form.
3. Enter the **Department code** (the system auto-capitalizes the code), the **Vietnamese name**, and the **English name**.
4. Click **Save**.

To edit: select a row in the grid, the information loads into the form (the department code is locked), adjust the name, then **Save**. To delete: select a row and click **Delete**.

### Main fields

- **Department code:** The primary key, required, no duplicates. The system auto-capitalizes it when you leave the field.
- **Vietnamese name / English name:** The department name in both languages.

### Function buttons

- **New:** Open a blank form to enter a new department (requires create permission).
- **Save:** Record a new or updated department (requires update permission).
- **Delete:** Delete the selected department (requires delete permission).
- **Export Excel:** Export the displayed department list to an Excel file.

> **Note:** A department that is in use (assigned to an employee or appearing on documents) cannot be deleted — the system reports that it cannot be deleted. You must remove the link everywhere it is used before deleting.

> **Cross-module link:** The department code is selected in the **Department** field when declaring an employee in the Employee List, and is used as a dimension for tracking costs/receipts-payments by division.
