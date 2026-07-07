# Sales Module (Sales Order)

The Sales module manages the entire sales process from quotation to delivery and returns (if any), and links data to the Accounts Receivable (AR) module. This is the starting point of the revenue data flow in the ERP system.

### Overall business process

A complete sales cycle goes through the following steps:

1. **Price list** — set up sales unit prices by customer, item, and effective period.
2. **Quotation (SQ)** — send a quotation to the customer; once approved, it can generate a price list and be converted into a sales order.
3. **Sales order (SO)** — record the customer's order: item, quantity, unit price, delivery date, delivery address.
4. **Sales goods issue / Delivery note (S2)** — created from the sales order, reduces inventory and serves as the basis for issuing an invoice.
5. **Sales return** — process goods returned by the customer (if any).
6. **Matching output invoices** — reconcile and attach output VAT invoices to sales vouchers, then transfer to AR.

### Module documentation structure

The module documentation is divided by functional section, matching the software menu:

- **Data entry section** — create and edit sales vouchers: price list, quotation, sales order, delivery note, sales return, matching output invoices.
- **Processing section** — submit, approve, and status-transition steps for vouchers (Submit / Approve, Daily SOP delivery planning).
- **Reporting section** — reports on sales performance, delivery, backlog orders, unit prices, import/export.

### Voucher status

Sales vouchers operate according to the following statuses:

- **Open**: the voucher was just created and can be edited/deleted/copied.
- **Processing**: entered into the process (delivery has occurred); only a limited set of fields can be edited.
- **Completed**: the process has ended and the voucher cannot be edited; it can be reopened (ReOpen) to Processing if you have the permission.
- **Cancelled**: the voucher has been cancelled and cannot be edited.

### Common shortcuts

- **F3**: open the selection list (customer, item, tax, payment term, warehouse, etc.) at the current field.
- Standard toolbar action buttons: **New**, **Save**, **Copy**, **Delete**, **Print**, **Close**.
