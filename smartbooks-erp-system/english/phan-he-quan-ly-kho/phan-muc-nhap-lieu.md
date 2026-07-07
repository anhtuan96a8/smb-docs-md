# Data Entry Section — Inventory Management Module

This section explains how to create and edit the vouchers that change inventory: Inventory Request, Stock Transfer, Stocktaking, Stock Adjustment, Other Input, and Other Output.

---

### Inventory Request (IR)

**Scope:** The requesting department creates a request to issue or transfer materials/goods. Once approved, the IR voucher is the basis for a stock transfer or stock issue.

> **Business example:** Request IR26/050030 dated 11/05/2026 — issue 500 kg of NVL001 from the main warehouse to the production warehouse.

<figure><img src="../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

Go to **Menu → Inventory Management → Inventory Request**. Steps: click **New**, choose the **Date**, **Issuing warehouse / Receiving warehouse**, enter each line's **Item** (F3) and **Quantity**, then **Save** and submit in the processing section.

> **Note:** Only an approved IR can generate the corresponding stock transfer voucher.

---

### Stock Transfer (TS)

**Scope:** Transfers goods between internal warehouses, with lot and location management. This voucher records the stock decrease at the source warehouse and waits for confirmation to record the stock increase at the destination warehouse.

> **Business example:** Voucher TS26/050012 dated 12/05/2026 — transfer 500 kg of NVL001 from the main warehouse (WH01) to the production warehouse (WH02).

<figure><img src="../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

Go to **Menu → Inventory Management → Stock Transfer**. Steps:

1. Click **New**; the voucher number is generated automatically on save.
2. Choose the **Date**, **Issuing warehouse**, **Receiving warehouse**. It can be created from a source (IR request / R2 production receipt / S4 issue).
3. Enter each line: **Item** (F3), **Quantity**, **Lot** and location if lot management applies.
4. Click **Save**. Then perform **Stock Transfer Confirmation** at the destination warehouse (processing section) to complete the stock increase.

- **Function buttons:** New / Save / Copy / Delete; Submit/Confirm; Print voucher; Download template / Import from Excel.

> **Note:** For lot-managed goods, you must select the correct lot and follow the stock issue rule (for example, FIFO) per configuration. Stock at the destination warehouse increases only after confirmation.

---

### Stocktaking (Stock Check — MFSC)

**Scope:** Physical count of inventory compared against the ledger at a point in time. Once approved, the system automatically generates an adjustment voucher (AJ) for the difference.

> **Business example:** Stock check voucher MFSC26/050004 at the end of May 2026 at warehouse WH01 — the system loads the ledger balance by item/lot so you can enter the actual counted quantity.

<figure><img src="../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

Go to **Menu → Inventory Management → Stocktaking**. Steps:

1. Click **New**, choose the **Warehouse** and **Item group (class)** to check; the system loads the list of items/lots along with the ledger balance.
2. Enter the **Actual quantity** counted for each line (or import from Excel).
3. Click **Save**, then **Submit for approval**.
4. The approver **Approves** the voucher; the system automatically generates an adjustment voucher (AJ) for the difference between actual and ledger.

- **Function buttons:** New / Save / Copy; Import from Excel; Submit for approval / Approve / Reject / Cancel; Revert.

> **Note:** Surplus/shortage differences after stocktaking are handled through the auto-generated adjustment voucher; do not edit inventory directly.

---

### Stock Adjustment (AJ)

**Scope:** Increases or decreases inventory based on stocktaking results or other reasons (shrinkage, discrepancy). It may be generated automatically by stocktaking or created manually.

Create the adjustment voucher, choose the **Warehouse**, and for each line enter the **Item**, **Lot**, **Adjustment quantity (+/−)** and reason, then save and post.

> **Note:** The adjustment voucher directly affects inventory and cost of goods; check carefully before posting.

---

### Other Input (Other Stock Receipt)

**Scope:** Goods receipt not related to purchasing/manufacturing (for example, receipt of gifts, return of assets, surplus receipt). Records the inventory increase by item.

<figure><img src="../.gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

Create the voucher, choose the **Receiving warehouse**, and for each line enter the **Item**, **Quantity**, **Unit price** (if needed for cost of goods) and reason, then save.

---

### Other Output (Other Stock Issue)

**Scope:** Goods issue not related to sales/manufacturing (for example, internal use, disposal, gifts). Records the inventory decrease by item.

Create the voucher, choose the **Issuing warehouse**, and for each line enter the **Item**, **Lot**, **Quantity** and reason, then save.

> **Note:** Other input/other output vouchers must be posted in the processing section to be officially updated into inventory.
