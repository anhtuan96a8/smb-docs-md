# Employee List

**When to use:** Declare the employee list to use in receipt/payment vouchers (payee/payer), advances, advance settlements, and to track advance receivables by employee. Each employee is linked to one department and one position.

<figure><img src="../../.gitbook/assets/ca-danh-muc-nhan-vien.png" alt=""><figcaption></figcaption></figure>

To declare an employee:

1. Go to **Menu → Accounting → Cash → Employee List**.
2. Click **New** to open a blank form.
3. Enter the **Employee code** and **Employee name**.
4. Select the **Department** and **Position**: type the code directly or press **F3** at the field to open the department/position lookup table and select.
5. Enter additional **Phone** and **Address** if needed.
6. Click **Save**.

To edit: select a row in the grid, the information loads into the form (the employee code is locked), make changes, then **Save**. To delete: select a row and click **Delete**.

### Main fields

- **Employee code:** The primary key, required, no duplicates.
- **Employee name:** Required.
- **Department:** Selected from the Department List; the system checks that the department code exists on Save.
- **Position:** Selected from the Position List; the system checks that the position code exists on Save.
- **Phone, Address:** Contact information, optional.

### Function buttons

- **New:** Open a blank form to enter a new employee (requires create permission).
- **Save:** Record a new or updated employee (requires update permission).
- **Delete:** Delete the selected employee (requires delete permission).
- **Export Excel:** Export the displayed employee list to an Excel file.
- **F3 (at the Department / Position field):** Open the lookup table to quickly select a declared department or position.

> **Note:** The department and position must be declared beforehand in the Department List and Position List; if you enter a code that does not exist, the system reports an error and cannot save.

> **Cross-module link:** The employee code is selected on receipt/payment vouchers when tracking the payee/payer, advances, and advance settlements.
