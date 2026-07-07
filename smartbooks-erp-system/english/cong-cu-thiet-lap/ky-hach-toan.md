# Posting Period (ERP Posting Period)

**When to use:** Declare and manage the list of posting periods by month; open, close, or lock a period for stock check by warehouse. The period status controls the entry and posting of documents within that period.

> _Screenshot: to be provided._

The screen consists of a list of periods and an add/edit period dialog.

To manage posting periods:

1. Go to **Menu → Setup Tools → Posting Period**.
2. Click **New**, select the **month** of the period; the system automatically generates the **Period code** and **Period name**.
3. Select the **Period status** and enter the applicable date ranges if needed.
4. Click **Save**.

### Main fields

- **Period code / Period name:** Generated automatically by the selected month; no manual entry needed.
- **Period status:** Three statuses:
  - **Open:** Allows entry and posting of documents in the period.
  - **Closing Period:** The default status when creating a new period; restricts document operations in the period.
  - **Lock For Stock Check:** Locks the period for stock check, can be locked by individual warehouse.
- **Warehouse:** Used only when locking for stock check by a specific warehouse; the system checks that the warehouse exists.
- **Date ranges:** Posting date, document date, and due date applicable to the period.

### Function buttons (web)

- **New / Copy:** Create a new period or copy from an existing one.
- **Edit:** Edit a created period.
- **Delete / Delete multiple rows:** Delete one or more selected periods.
- **Save:** Records the period. Requires the corresponding permission.

> **Note:** Closing or locking a period affects all operations arising within that period — close only after data checks are complete. System constraints: reopening a period is not allowed while a later period is in a status other than "Open," and deleting a period is not allowed while a later period is not yet open. To edit a document in a closed period, you must reopen the period first. Only authorized users can add/edit/delete periods.
