# Purchase Order Module

The Purchase Order module manages the entire purchasing process from request and ordering through to goods receipt and returns to vendors (if any), while also linking data to the Accounts Payable (AP) module. This is the starting point for the flow of purchase cost data and vendor payables in the ERP.

### Overall business process

1. **Vendor price list** — set up purchase unit prices by vendor and item.
2. **Purchase request (PR)** — the department with a need creates a request; once approved, it becomes the basis for creating a purchase order.
3. **Purchase order (PO)** — order from the vendor: item, quantity, unit price, delivery deadline. A PO can be created new or created from an approved PR.
4. **Purchase order receipt (Order Receipt)** — receive goods into the warehouse against the PO, increasing inventory.
5. **Return to vendor** — process goods returned to the vendor (if any).
6. **Update input invoices** — reconcile and attach input VAT invoices to receipt vouchers, transferring them to AP.

### Module document structure

- **Data entry section** — vendor price list, purchase request, purchase order, PO unit price update, receipt note, return to vendor, update input invoices.
- **Processing section** — submit/approve PR and PO, material requirement planning (MRP).
- **Reporting section** — PR/PO status, outstanding orders, goods received not yet invoiced, monthly purchase situation, outsourcing reports.

### Voucher status

Same as other vouchers in the ERP: **Open** (open, editable), **Processing** (in progress, limited editing), **Completed** (completed), **Cancelled** (cancelled). By default a new voucher is Open, currency VND with an exchange rate of 1.

### Common shortcuts

- **F3**: open a selection list (vendor, item, tax, payment terms, warehouse, etc.).
- Standard action buttons: **New**, **Save**, **Copy**, **Delete**, **Print**, **Close**.
