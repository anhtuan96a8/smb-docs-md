# Payment terms (Terms List)

**When to use:** Declare payment terms/periods (for example 30 days, 60 days) used for customers, vendors, and purchasing/sales vouchers to calculate the due date.

> _Screenshot: to be provided._

Each term declares the number of days allowed for payment counting from the voucher date, along with a discount (if any). The term is assigned as the default for a customer/vendor and is filled in automatically when creating a sales/purchase order.

### New

1. Go to **Menu → Master data → Payment terms**.
2. Click **New** (or Ctrl+N).
3. Enter the **Terms code**, **Name**, **Number of days**, and **Discount** (if any).
4. Click **Save** (or Ctrl+S).

### Edit

1. Select the row to edit to load its information into the form (the terms code is locked and cannot be changed).
2. Adjust the number of days, discount, or description, then click **Save**.

### Delete

1. Select the row to delete, click **Delete** (or Ctrl+D) and confirm. A term currently used for a customer, vendor, or voucher cannot be deleted.

### Main fields

- **Terms code:** the payment terms code (required).
- **Vietnamese name / English name:** description of the term; at least one of the two must be entered (required).
- **Number of days:** the number of days to the payment due date counting from the voucher date, cannot be negative (required). For example, enter 30 for a 30-day term.
- **Discount:** the discount rate (if any), cannot be negative.

### Function buttons

- **New / Save / Delete:** add, save, and delete a term.
- **Export Excel:** export the currently displayed terms list to an Excel file.

> **Note:** When creating a sales/purchase order, the system takes the term assigned to the customer/vendor and adds the number of days to the voucher date to determine the payment due date.
