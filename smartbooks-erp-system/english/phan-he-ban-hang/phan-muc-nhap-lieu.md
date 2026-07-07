# Data entry section — Sales Module

This section explains how to create and edit the input vouchers of the sales process: Price list, Quotation, Sales order, Delivery note, Sales return, and Matching output invoices.

---

### Price list (Price List)

**When to use:** Set up sales unit prices by customer and item so the system automatically pulls the price when creating a Quotation or Sales order. You should update the price list before starting the sales cycle for the period.

> **Business example:** Price list for May 2026 for customer ABC — item SP001 with unit price 120,000 VND, effective from 01/05/2026, minimum order quantity (MOQ) 100 units.

<figure><img src="../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure>

Go to **Menu → Sales → Price list** to open the list. The screen displays as a grid; you can filter by date range, month, status, customer, item, or item group.

Steps to enter a price list:

1. Click **New** to create a price list; or use the import-from-Excel function for large volumes.
2. Select the **Customer** (F3), **Effective date**, and **Currency**.
3. For each detail line: select the **Item**, enter the **Unit price**, **Minimum order quantity (MOQ)**, and applicable conditions.
4. Review and click **Save**.

- **Import from Excel:** Click **Download template** to get a template file with the correct structure, fill in the data, then use **Read file / Import** to load it into the system. The system validates the data before saving.
- **Function buttons:** Export Excel (multiple sheets), Print price list, Delete line / Delete list, New, Save.

> **Note:** The unit price on a Sales order is pulled automatically from the effective price list. If the user edits the unit price directly on the order to differ from the price list price, the system breaks the price-source link for that line.

---

### Quotation (Sales Quotation — SQ)

**When to use:** Create a quotation to send to the customer before finalizing the order. Once approved, the quotation can generate a price list and be used as the source to create a Sales order, avoiding re-entry of data.

> **Business example:** Quotation SQ26/050007 dated 08/05/2026 for customer ABC — 3 item lines, total value 45,000,000 VND, payment term 30 days.

Go to **Menu → Sales → Quotation**. Steps to create a quotation:

1. Click **New**; leave the voucher number for the system to generate on save.
2. Enter the **Quotation date**, select the **Customer** (F3), **Currency**, and **Exchange rate** (VND defaults to an exchange rate of 1).
3. Select the **Payment term**, **Person in charge**, and enter the **Description VN / EN / KR**.
4. Enter each detail line: **Item** (F3), **Unit of measure**, **Quantity**, **Unit price**, **Tax rate**, **Discount**. The system automatically calculates the amount, tax amount, and total.
5. Click **Save**, then move to the **Submit / Approve** step in the processing section.

- **Header:** Quotation number (auto-generated, F3 to look up old quotations), Date, Customer, Currency / Exchange rate, Payment term, Person in charge, Description.
- **Detail grid:** Item, Unit of measure, Quantity, Unit price, Tax rate / Tax amount, Discount, Amount, Reference inventory.
- **Function buttons:** Submit, Approve / Reject / Unapprove, Complete, Cancel, Print quotation, Download template / Import details from Excel, View log.

> **System validations on Save:** The quotation date and period must be valid; the VND currency must have an exchange rate of 1; there must be at least one valid detail line (item exists, unit, quantity > 0, unit price ≥ 0).

---

### Sales order (Sales Order — SO)

**When to use:** Record the customer's official order: item, quantity, unit price, delivery time, and delivery address. The sales order is the basis for creating the Delivery note (goods issue) and links to the output invoice.

> **Business example:** Sales order SO26/050012 dated 10/05/2026, paying customer ABC, sub-customer ABC-CN1 — item SP001 quantity 500 units, unit price 120,000 VND, delivery date 20/05/2026, delivered to the customer's warehouse.

<figure><img src="../.gitbook/assets/image (38).png" alt=""><figcaption></figcaption></figure>

Go to **Menu → Sales → Sales order** to open the list; you can change the period to view old orders or filter by customer / SO number. Click **New** to open the entry screen.

Steps to create a sales order:

<figure><img src="../.gitbook/assets/image (39).png" alt=""><figcaption></figcaption></figure>

1. Click **New**; leave the **SO number** blank — the system generates it on save (press **F3** to view/look up old orders).
2. Enter the **Date**, select the **Paying customer** (F3). This field is required so the system can load the SO number and related information.
3. Select the **Sub-customer** if the receiving customer is separate; if not separate, select the same code as the paying customer.
4. Check the **Currency** and **Exchange rate** (VND defaults to 1; foreign currency requires the correct exchange rate).
5. Enter the **Delivery date**, **Payment term** (F3), **Person in charge**, **Delivery address**, **Description VN / EN / KR**.
6. Enter each detail line in the grid: **Item** (F3), **Unit of measure**, **Order quantity**, **Unit price**, **Tax rate**, **Discount**, line **Delivery date**. The system automatically pulls the unit price from the effective price list and displays reference inventory.
7. Check the total before tax, tax amount, and grand total, then click **Save**.

- **Header:**
  - SO number: auto-generated on save, not editable; F3 to look up old orders.
  - Date / Period: based on the creation date and period configuration.
  - Paying customer / Sub-customer: the paying customer is the main customer code; the sub-customer is the receiving location, used when creating the delivery note (S2), packing, and printing vouchers by sub-customer.
  - Currency / Exchange rate: defaults to VND, exchange rate 1.
  - Delivery date: the expected date goods leave the warehouse.
  - Payment term / Person in charge / Delivery address / Description.
  - Source quotation: if the order is created from a quotation, the system stores the reference quotation number.
- **Detail grid:**
  - Item / Unit of measure / Sales unit: select the item and unit; the system pulls the unit price and inventory.
  - Order quantity / Unit price / Discount / Tax rate: the system automatically calculates the amount and tax amount based on the exchange rate.
  - Delivery date (line): the expected delivery date of each item.
- **Function buttons:**
  - New / Save / Copy / Delete / Close: standard actions.
  - Complete: change from Processing to Completed.
  - ReOpen: bring back from Completed to Processing for editing (requires permission).
  - Cancel: open a dialog to enter the reason; only orders in Open status can be cancelled.
  - Print voucher: print/export the sales order to PDF using a template.
  - Download template / Import from Excel: download the template file, fill in the line details, then import into the grid (reads the Excel file directly, without a server import step).
  - Create S2 (Delivery note): switch to the delivery note screen based on the current order data.

- **Creating a sales order from a quotation:** When you open an order from a quotation, the system automatically loads the detail lines from the quotation, attaches the source (quotation / quotation line), and sets **Order quantity = Quotation quantity − Delivered quantity**. This avoids over-delivery and re-entry.

> **Note on editing by status:**
> - **Open** status: edit/delete all master and detail data.
> - **Processing** status: only certain descriptive fields can be edited (description, contact person, notes, totals). For a line that has been delivered (has a delivered quantity), only quantity/amount/discount/notes can be edited; lines not yet delivered can be fully edited; only lines not yet delivered can be deleted.
> - Orders in **Completed** or **Cancelled** status cannot be saved.

> **System validations on Save:**
> - Required: Date, Payment term, Currency, Exchange rate, Paying customer, Sub-customer.
> - The paying customer must be active; the sub-customer must be valid (same as the paying customer, or belonging to a parent–child relationship, or with an effective relationship configured).
> - The VND currency must have an exchange rate of 1.
> - There must be at least one detail line; each line requires a valid item, delivery date, sales unit, quantity > 0, unit price ≥ 0.
> - The order quantity must be greater than or equal to the delivered quantity; the delivered quantity must not be negative.

> **Setting up parent–child customer relationships:** If the business sells to a paying customer but delivers to multiple receiving points (sub-customers), the parent–child relationship must be set up **before creating the order**. When creating a delivery note (S2) from the order, the system copies the paying customer and sub-customer according to the setup; if not set up, the delivery note/packing/printing may not route to the correct sub-customer.

---

### Delivery note — Sales goods issue (S2)

**When to use:** Created from the sales order to reduce inventory and serve as the basis for issuing an invoice. Detailed warehouse operations (receipt/issue, posting) belong to the Inventory Management module; here the note is generated based on the remaining quantity of the sales order.

<figure><img src="../.gitbook/assets/image (49).png" alt=""><figcaption></figcaption></figure>

From the sales order, click **Create S2** to switch to the delivery note screen with the lines and quantities pulled from the current order. Check the issuing warehouse, the actual delivery quantity, and save to reduce inventory.

> **Note:** The delivery quantity must not exceed the remaining quantity of the order. After delivery, the delivered quantity on the order is updated and constrains the editing of the corresponding line.

---

### Sales return (Sales Return)

**When to use:** Record goods returned by the customer after delivery, serving as the basis for goods receipt back into the warehouse and adjusting the corresponding liabilities/invoices.

<figure><img src="../.gitbook/assets/image (98).png" alt=""><figcaption></figcaption></figure>

Create a sales return voucher referencing the original delivery note/order, select the item and return quantity, the receiving warehouse, then save. The system increases inventory by item and creates the basis for adjusting revenue/liabilities.

---

### Matching output invoices (Matching Output Invoices)

**When to use:** Reconcile and attach output VAT invoices to the sales/delivery vouchers already generated, and transfer the revenue and output tax data to the Accounts Receivable (AR) module.

<figure><img src="../.gitbook/assets/image (54).png" alt=""><figcaption></figcaption></figure>

Select the period and the delivery notes that need invoicing, enter/attach the invoice information (number, symbol, date), check the value match, then update. After updating, the voucher is linked to AR to track liabilities and declare output tax.

> **Note:** The invoice information (number, symbol, date) must be entered exactly as on the issued VAT invoice to support reconciliation and tax declaration.
