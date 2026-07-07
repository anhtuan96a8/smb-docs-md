# Data entry section — Purchase Order Module

This section explains how to create and edit the input vouchers of the purchasing process: Vendor price list, Purchase request, Purchase order, PO unit price update, Receipt note, Return to vendor, and Update input invoices.

---

### Vendor price list (Vendor Price List)

**When to use:** Set up purchase unit prices by vendor and item so the system automatically pulls the price when creating a Purchase order. It should be updated before starting the purchasing cycle for the period.

> **Business example:** Purchase price list for May 2026 of vendor NCC01 — material NVL001 at a unit price of 45,000 VND, effective from 01/05/2026.

<figure><img src="../.gitbook/assets/image (63).png" alt=""><figcaption></figcaption></figure>

Go to **Menu → Purchasing → Vendor price list**. You can filter by date range, vendor, item, and item group.

Steps: click **New** (or import from Excel via the **Download template** button then **Import**), select the **Vendor** (F3) and **Effective date**, enter each **Item** and **Unit price** line, then **Save**.

- **Function buttons:** Export Excel, Print price list, Delete line / Delete list, New, Save.

> **Note:** The unit price on a purchase order is pulled automatically from the price list still in effect; if you edit the price directly on the PO to differ from the price list, that line is disconnected from its price source.

---

### Purchase request (Purchase Request — PR)

**When to use:** The department with a need creates a request for materials/goods. Once approved, the PR is the basis for creating a purchase order; the PO pulls back the PR lines that still have quantity not yet purchased.

> **Business example:** PR26/050020 dated 09/05/2026 — requesting the purchase of NVL001, quantity 1,000 kg, to serve manufacturing order MO26/050003.

Go to **Menu → Purchasing → Purchase request**. Steps:

1. Click **New**; leave the PR number for the system to generate automatically on save. Default status is Open, the date is today, and the person in charge (PIC) is the current user.
2. Enter **Date**, **Currency / Exchange rate** (VND defaults to 1), and **Description**.
3. Enter each detail line: **Item** (F3), **Unit of measure**, **Requested quantity**, and required date.
4. Click **Save**, then submit for approval in the processing section.

- **Function buttons:** Submit / Approve / Reject, Print request, Download template / Import from Excel, View log. When you open a PR, the system displays both the list of POs created from the PR and the approval history.

> **Note:** Only an approved PR can create a PO. The remaining quantity for creating a PO = requested quantity − quantity already ordered.

---

### Purchase order (Purchase Order — PO)

**When to use:** Order from the vendor: item, quantity, unit price, delivery deadline. The PO is the basis for receiving goods (goods receipt) and linking to input invoices. A PO can be created new directly or created from an approved PR.

> **Business example:** Purchase order PO26/050015 dated 10/05/2026, vendor NCC01 — NVL001 quantity 1,000 kg, unit price 45,000 VND, expected delivery date 18/05/2026.

<figure><img src="../.gitbook/assets/image (70).png" alt=""><figcaption></figcaption></figure>

Go to **Menu → Purchasing → Purchase order** to open the list; filter by period / vendor / PO number. Click **New** to enter data.

Steps to create a purchase order:

<figure><img src="../.gitbook/assets/image (71).png" alt=""><figcaption></figcaption></figure>

1. Click **New**; leave the **PO number** empty, the system generates it automatically on save (F3 to look up an old order).
2. Enter **Date**, select the **Vendor** (F3). This field is required.
3. Check the **Currency** and **Exchange rate** (VND defaults to 1; for foreign currency you must enter the correct exchange rate).
4. Enter **Expected delivery date**, **Payment terms** (F3), **Person in charge**, **Description VN / EN / KR**.
5. Enter each detail line: **Item** (F3), **Unit of measure**, **Quantity**, **Unit price**, **Tax rate**, **Discount**, and the **Delivery date** of the line. The system automatically pulls the unit price from the vendor price list.
6. Check the pre-tax total, tax amount, and grand total, then click **Save**.

- **Header:** PO number (auto-generated, F3), Date / Period, Vendor, Currency / Exchange rate, Delivery date, Payment terms, Person in charge, Description.
- **Detail grid:** Item, Unit of measure, Quantity, Unit price, Tax rate / Tax amount, Discount, Amount, Delivery date.
- **Function buttons:** New / Save / Copy / Delete / Close; Complete; ReOpen; Cancel (enter reason); Print request; Download template / Import from Excel.

- **Create a purchase order from a PR:** When you open a PO from an approved PR, the system loads the lines from the PR, sets the source, and sets the quantity based on the remaining quantity not yet purchased on the PR; after saving the PO, the ordered quantity and PR status are updated.

> **Note on editing by status:** Open allows full editing; Processing allows editing only some fields and lines not yet received; you cannot save when Completed/Cancelled.

> **System validations on Save:** Date, Vendor, Currency, and Exchange rate are required; VND must have an exchange rate of 1; there must be at least one valid detail line (item exists, unit, quantity > 0, unit price ≥ 0); ordered quantity ≥ received quantity.

---

### PO unit price update (Update Unit Price PO)

**When to use:** Update unit prices in bulk for purchase orders already created when prices change or when finalizing prices with the vendor, instead of opening and editing each order individually.

Select the period and the orders/items to update, enter the new unit price, then save. The system updates the corresponding amount and tax.

---

### Purchase order receipt (Order Receipt)

**When to use:** Receive goods into the warehouse against the purchase order, increasing inventory and serving as the basis for invoice reconciliation. Detailed warehouse operations belong to the Warehouse Management module; the receipt note is generated based on the remaining quantity of the PO.

<figure><img src="../.gitbook/assets/image (77).png" alt=""><figcaption></figcaption></figure>

From the purchase order, create a receipt note with lines and quantities taken from the PO, check the receiving warehouse and the actual received quantity, then save to increase inventory.

> **Note:** The received quantity cannot exceed the remaining quantity of the PO. After receiving, the received quantity on the PO is updated.

---

### Return to vendor (Return to Vendor)

**When to use:** Record goods returned to the vendor after they have been received into the warehouse, serving as the basis for decreasing inventory and adjusting payables/invoices.

<figure><img src="../.gitbook/assets/image (81).png" alt=""><figcaption></figcaption></figure>

Create a return note referencing the original receipt note/PO, select the items and return quantity and the issuing warehouse, then save.

---

### Update input invoices (Update Input Invoices)

**When to use:** Reconcile and attach input VAT invoices to the receipt notes that have arisen, transferring the purchase cost data and input tax to the Accounts Payable (AP) module.

<figure><img src="../.gitbook/assets/image (88).png" alt=""><figcaption></figcaption></figure>

Select the period and the receipt notes to attach invoices to, enter the invoice information (number, symbol, date), check that the values match, then update. After updating, the voucher is linked to AP.

> **Note:** The invoice information must be entered exactly as on the VAT invoice received, to support reconciliation and input tax declaration.
