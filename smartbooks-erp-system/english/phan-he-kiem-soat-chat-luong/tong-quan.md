# Quality Control Module (Quality Control — QC)

The Quality Control module manages quality inspection at points across the supply and production chain: input inspection (IQC), in-process inspection (PQC), and output inspection (OQC). Inspection results are linked to purchase receipts, manufacturing orders, and finished goods, forming the basis for acceptance/rejection (NG) and defect tracking.

### Types of inspection

- **IQC (Input Quality Control):** quality inspection of purchased goods on receipt. Linked with the purchase receipt in the Purchasing module.
- **PQC (Process Quality Control):** quality inspection during production, by operation/manufacturing order.
- **OQC (Output Quality Control):** quality inspection of output finished goods before goods receipt/delivery.

### Module document structure

- **Data entry section** — IQC, PQC, OQC inspection vouchers.
- **Report section** — daily IQC/OQC inspection, IQC defect status, summary of goods awaiting inspection and defective (NG) goods.

### Characteristics

Each inspection voucher records a **Pass/Fail (NG)** result, the inspected quantity, the defect quantity, and the defect type according to the defect list (QC Defect). Inspection results affect whether goods are accepted into the warehouse or moved forward to the next operation.

### Common shortcuts

- **F3**: open the selection list (item, source voucher, defect type, etc.).
- Standard action buttons: **New**, **Save**, **Copy**, **Delete**, **Print**, **Close**.
