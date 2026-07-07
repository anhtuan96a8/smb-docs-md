# Inventory Approval

**When to use:** Accounting reviews and posts inventory documents arising in the Inventory/Production modules (purchase receipts, sales issues, production issues/receipts, transfers, adjustments) into the accounting books — assigning the inventory account and contra account, handling taxes (import, VAT, special consumption tax, etc.) if any, then posting them to the general ledger (GL). This is the bridge that ensures inventory receipt/issue/on-hand values are recorded to the correct accounts on the financial statements.

<figure><img src="../../.gitbook/assets/ia-duyet-ton-kho-ke-toan.png" alt=""><figcaption></figcaption></figure>

### Inventory movement types being approved

The screen pulls source documents from the Inventory/Production modules by type (TranType):

- **R1 – Purchase receipt**, **R2 – Finished-goods receipt**, **R3/R4 – Other receipt / return receipt**.
- **S1 – Material issue for production**, **S2 – Sales/delivery issue**, **S3 – Other issue**, **S4 – Return/consignment issue**.
- **TS – Transfer** (on save, split into a Receipt/Issue pair at the two warehouses).
- **AJ – Inventory adjustment** (uses a dedicated adjustment account).

### Approval and posting steps

1. Click **New**. Check the **Document date** and **Period** (must belong to an open period).
2. Select the **Movement Type (TranType)** to approve; for types with a partner (R1/R4/S2/S4) also select the **Partner (Customer/Supplier)**, **Currency**, and **Exchange rate**.
3. Click **Select** to open the list of eligible **source inventory slips** for the chosen type → select the slip and the detail lines to include.
   - The system **blocks mixed selection** across different partner / currency / exchange rate / order type (PoType).
   - Source lines are **grouped by item / unit price / warehouse**; R1–R4 net receipts against returns; S2–S4 net sales against returns; TS adds the destination warehouse.
4. For each line, assign/check the **Inventory account** and **Contra account** (by movement type; the **CDType** of each line is mandatory).
5. If a purchase item (R1) with tax: declare the **import tax / VAT / special consumption tax / anti-dumping** in the tax section; enter the tax account and amount.
6. Check the totals (quantity, value, tax amount) then click **Save**.
7. Click **Post (Rlsed)** to post the inventory entry to the general ledger. To edit, **Unrelease** it.

### Field explanations

- **General information:** Document number, Date, Period, Movement Type, Partner (Customer/Supplier), Currency/Exchange rate, Account, **Consignment** flag.
- **Detail grid:** Line type (CDType), Item, Warehouse (and Destination warehouse for transfers), Quantity, Value, Inventory/Contra account, link to the source inventory slip.
- **Tax section:** tax type, tax rate, tax account, tax amount (mainly applicable to purchase receipts).

### Function buttons (web interface)

**New**, **Save**, **Post** (Rlsed), **Unrelease**, **Select/Search** source inventory slip, **Delete line**, **Allocation** (landed costs for purchases), **Print**, **Export to Excel**, **Close**. Once posted, the form is locked against editing.

> **System validations on Save:**
> - **Period not closed**; document date belongs to the period.
> - A **Movement Type**, at least one detail line, and a **CDType** on each line are required.
> - For R1/R2/R3/R4/S2/S4 an **Account** is required; the quantity of R1/R4/S2/S4 must **not be negative**.
> - R1 with tax: a valid **tax account** and tax amount are required.
> - Source selection must be **the same partner, currency, exchange rate, and order type**.

> **Note:**
> - **Transfer (TS):** on save, a single line is split into a **Receipt/Issue** pair at the origin and destination warehouses. **Consignment (S2/S4):** may be saved as a transfer and change the consignment warehouse.
> - Stock check on posting: the system has a negative-stock check switch (default per store configuration); if enabled, a slip that would drive stock negative is blocked.
> - After posting, receipt/issue/on-hand values are recorded to the correct inventory accounts on the balance sheet and reports. Reconcile differences using **Utilities → Inventory–GL Reconciliation**.

### Account mapping

Each inventory document line is assigned up to 5 account types: **Inventory account (InventoryAcct)**, **COGS (COGSAcct)**, **Revenue (RevenueAcct)**, **Contra account (OffsAcct)**, and **Payable/Receivable account (DebtAcct)** — depending on the movement type, the relevant accounts are used (e.g., a sales issue S2 uses inventory + COGS + revenue + receivable; an adjustment AJ uses inventory + contra).

The default account set is taken from the **Class Config** — assigned by the combination of **item class + warehouse + movement type** — and the item's **Class** master data. During approval, the system suggests accounts based on this configuration; accounting reviews and adjusts as needed.

> **Organization-specific configuration:** The specific account set for each item class/warehouse/movement type is declared by the organization in **Class Config** and **Class**. See those two screens to set them up.
