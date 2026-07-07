# Manufacturing Module

The Manufacturing module manages the production process from the bill of materials (BOM), manufacturing orders (MO), material issues, and finished goods receipts through to work-in-progress (WIP) tracking and lot management. The module is tightly linked with Inventory Management (material issue, finished goods receipt) and with production cost calculation.

### Overall business process

1. **Bill of materials (BOM)** — declare the material components and ratios required to produce one finished good.
2. **Manufacturing order (MO)** — create a manufacturing order for a finished good with quantity and timing; pull the BOM to determine material requirements.
3. **Material issue for manufacturing order (S1)** — issue materials from the warehouse for the MO, reducing material inventory.
4. **Finished goods receipt from MO (R2)** — receive completed finished goods into the warehouse, increasing finished goods inventory.
5. **Generate lot / packing (Gen Lot Packing)** and **order unpack (MO Unpack)** — manage lots and make adjustments when needed.
6. **In-process quality control (QC MO)** — attach quality inspection to the manufacturing order.

### Module document structure

- **Data entry section** — BOM, manufacturing order, material issue for MO, finished goods receipt, generate lot/packing, QC by MO, order unpack.
- **Processing section** — production planning.
- **Report section** — manufacturing order status and summary, planning, daily production tracking, lot management, work-in-progress (WIP) evaluation.

### Status and characteristics

Manufacturing vouchers operate through the Open / Processing / Completed / Cancelled statuses. The difference between actual materials issued and the planned BOM is tracked to support analysis and cost calculation. Finished goods receipt and material issue simultaneously update inventory in the Inventory Management module.

### Common shortcuts

- **F3**: open the selection list (finished good, material, warehouse, operation, etc.).
- Standard action buttons: **New**, **Save**, **Copy**, **Delete**, **Print**, **Close**.
