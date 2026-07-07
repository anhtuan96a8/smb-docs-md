# Processing section — Sales Module

This section covers the steps to submit and approve vouchers and to plan deliveries. These are status-transition operations, not new data entry.

---

### Submit and approve sales orders (Submit / Approved)

**When to use:** After creating a sales order, the person in charge submits the order for the authorized level to approve before moving on to delivery. This step applies when the business enables the approval process for sales orders.

Processing steps:

1. Open the order to be submitted and click **Submit**. The order changes to pending-approval status.
2. The approver goes to the pending list and reviews the order content.
3. Click **Approve** to accept, or **Reject** with a reason.
4. After approval, the order is eligible to create a delivery note (S2).

> **Note:** Only orders in a valid status can be submitted/approved. Action buttons are shown according to the user's permissions (submit, approve, reject).

---

### Approve quotations (SQ Approval)

**When to use:** The quotation (Sales Quotation) approval list. Allows filtering and batch approval of pending quotations.

Go to **Menu → Sales → Approve quotations**. The screen displays a list of quotations; filter by **Date range**, **Status**, **Customer**, **Warehouse (site)**, **Item group (class)**, **Item**.

Steps:

1. Set the filter conditions and click **Reload** to display the list of quotations to process.
2. Select one or more quotations.
3. Click **Approve** or **Reject / Unapprove** as appropriate.

> **Note:** You can select multiple customer / item codes via the F3 list to filter. Once approved, a quotation can generate a price list and serve as the source to create a sales order.

---

### Daily delivery plan (Daily SOP)

**When to use:** A report/screen to monitor the daily delivery plan, aggregating order and delivery data for planning. This screen is view-and-export only; it does not create/edit orders.

Go to **Menu → Sales → Daily SOP**. Select the **Warehouse**, **Currency** (defaults to VND), **Customer**, **Item**, and the time range, then click **Preview** to display the data. Use **Export Excel** to export a multi-sheet report.

> **Note:** The Preview and Export Excel buttons are shown according to the user's permissions (CanView, CanExport).
