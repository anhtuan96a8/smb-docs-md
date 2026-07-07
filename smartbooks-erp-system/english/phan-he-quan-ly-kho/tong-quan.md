# Inventory Management Module

The Inventory Management module tracks every stock movement and balance: inventory requests, stock transfers, stocktaking, stock adjustments, and other input/output. It is the central point for vouchers that change inventory from the Sales, Purchasing, and Manufacturing modules, and it is the basis for cost-of-goods calculation and inventory reports.

### Voucher groups and operation flow

- **Inventory Request (IR)** — the requesting department creates the request; once approved, it is the basis for a stock transfer or stock issue.
- **Stock Transfer (TS)** — transfers goods between warehouses, with lot and location management; requires a receipt confirmation step at the destination warehouse.
- **Stock Check (Stocktaking)** — physical count compared against the ledger; once approved, it automatically generates an adjustment voucher (AJ) for the difference.
- **Stock Adjustment (AJ)** — increases or decreases inventory based on stocktaking results or other reasons.
- **Other Input / Other Output** — goods receipt/issue not related to purchasing/sales/manufacturing (for example, receipt of gifts, issue for disposal).

### Module document structure

- **Data entry section** — inventory requests, stock transfers, stocktaking, stock adjustments, other input, other output.
- **Processing section** — posting/period closing (Post Transactions), request approval, stock check approval, stock transfer confirmation, all-transactions report.
- **Report section** — inventory balance, inventory movement, input/output reports, warehouse card, stocktaking, safety stock.

### Status and characteristics

Inventory vouchers operate through the statuses Open / Processing / Completed / Cancelled and must be **posted (Post)** to be officially updated into inventory and cost of goods. Many vouchers have **lot and location management**, and follow stock issue rules (for example, FIFO) depending on configuration.

### Common shortcuts

- **F3**: opens a selection list (item, warehouse, item group, etc.).
- Standard action buttons: **New**, **Save**, **Copy**, **Delete**, **Print**, **Close**.
