# Data entry section — Manufacturing Module

This section explains how to create and edit the vouchers of the production process: Bill of materials (BOM), Manufacturing order, Material issue for MO, Finished goods receipt, Generate lot/packing, QC by MO, and Order unpack.

---

### Bill of materials (BOM List)

**When to use:** Declare the material components and quantities required to produce one finished good. The BOM is the basis for a manufacturing order to calculate material requirements and for cost calculation.

> **Business example:** BOM for finished good TP001 — 1 product requires 0.5 kg of NVL001 and 2 units of NVL002; there may be multiple versions over time.

<figure><img src="../.gitbook/assets/image (90).png" alt=""><figcaption></figcaption></figure>

Go to **Menu → Manufacturing → Bill of materials (BOM)**. Steps:

1. Click **New**, select the **Finished good** (F3) and **Version / effective date**.
2. Enter each material line: **Material item** (F3), **Unit of measure**, **Quantity (amount per one unit of finished good)**, and loss ratio if any.
3. Click **Save**.

- **Function buttons:** New / Save / Copy / Delete; manage BOM versions; Print; Import from Excel.

> **Note:** When creating a manufacturing order, the system uses the BOM version currently in effect to calculate material requirements.

---

### Manufacturing order (Manufacturing Order — MO)

**When to use:** Create a manufacturing order for a finished good with quantity and timing; the system uses the BOM to determine material requirements. The MO is the hub for coordinating material issues and finished goods receipts.

> **Business example:** Order MO26/050003 dated 12/05/2026 — produce 1,000 units of TP001, expected completion 20/05/2026.

<figure><img src="../.gitbook/assets/image (96).png" alt=""><figcaption></figcaption></figure>

Go to **Menu → Manufacturing → Manufacturing order**. Steps:

1. Click **New**; the MO number is generated automatically on save.
2. Select the **Finished good** (F3), enter the **Quantity to produce**, **Expected start / completion date**, and the finished goods receipt warehouse.
3. The system loads material requirements based on the BOM; check and adjust if needed.
4. Click **Save**.

- **Function buttons:** New / Save / Copy / Delete; Complete; Print order; track progress.

> **Note:** The quantity of materials required is calculated as BOM quantity × production quantity. The difference between actual materials issued and the BOM is tracked to support cost calculation.

---

### Material issue for MO (Issue Materials — S1)

**When to use:** Issue materials from the warehouse for a manufacturing order, reducing material inventory. The voucher is created by MO and by the BOM requirement.

<figure><img src="../.gitbook/assets/image (115).png" alt=""><figcaption></figcaption></figure>

Go to **Menu → Manufacturing → Material issue for MO**. Select the **Manufacturing order (MO)**; the system loads the list of materials to be issued based on the BOM; enter/check the actual issue quantity, issuing warehouse and lot, then **Save**.

> **Note:** For lot-managed materials, you must select the correct lot according to the issue rule (for example, FIFO). Material issue updates inventory in the Inventory Management module.

---

### Finished goods receipt from MO (Receipt FG — R2)

**When to use:** Receive completed finished goods from a manufacturing order into the warehouse, increasing finished goods inventory. This is the basis for cost calculation and for making goods available for sale.

<figure><img src="../.gitbook/assets/image (101).png" alt=""><figcaption></figcaption></figure>

Go to **Menu → Manufacturing → Finished goods receipt**. Select the **Manufacturing order (MO)**, enter the **Finished good receipt quantity**, receiving warehouse and lot (if any), then **Save**.

> **Note:** The finished goods receipt quantity is reconciled against the quantity of the manufacturing order. The finished goods receipt affects the cost calculation of the period.

---

### Generate lot / packing (Gen Lot Packing) and Order unpack (MO Unpack)

**When to use:** Generate lots and pack finished goods according to lot management requirements; unpack the order to make adjustments when you need to swap/merge/split lots or cancel part of the receipt.

Create the corresponding voucher by MO, select the item/lot and quantity to pack or unpack, then save.

---

### Quality control by MO (QC MO List)

**When to use:** Attach a quality inspection step to a manufacturing order, linked with the Quality Control module (QC). See the detailed inspection steps in the QC module.

Go to **Menu → Manufacturing → QC by MO** to view the list of MOs requiring inspection and their quality inspection status.
