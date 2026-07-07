# Movement Type (Loại xuất/nhập kho)

**When to use:** Declare the receipt/issue/transfer transaction types to classify warehouse transactions in detail and configure their behavior when creating stock slips. Each type is linked to a **standard warehouse transaction group** (Tran Type) and determines whether it posts to accounting.

> _Screenshot: to be provided._

To declare a movement type:

1. Go to **Menu → Master data → Movement Type**.
2. Click **New**, enter the **Type code**, **Name** (VN/EN/KR), and select the **Transaction group (Tran Type)**.
3. Set the **Default** and **Post to accounting** flags if needed, then **Save**.

### Explanation of main fields

- **Type code:** The identifier of the transaction type, required, letters A–Z and digits 0–9 only, uppercase. It is an identifying key, so it should not be changed after slips have been created.
- **Name (VN/EN/KR):** The display name by language. The Vietnamese name is required; the English and Korean names are optional.
- **Transaction group (Tran Type):** The standard warehouse transaction group this type belongs to (R1–R4, S1–S4, TS, LM, AJ), required. Accepts only the standard values in the list.
- **Default:** The type pre-selected when creating a slip. Within the same transaction group only one type can be the default; turning it on for one row automatically clears the default on the other rows in the same group. Optional.
- **Post to accounting:** Determines whether vouchers of this type generate journal entries to the accounting ledger (GL). Optional.
- **Active:** Only active types are shown for selection when creating a slip. Optional.

### Function buttons

- **New:** Create a new transaction type.
- **View:** View the details of the selected row.
- **Edit:** Edit the selected row.
- **Copy:** Create a new row based on an existing one (a new code must be entered).
- **Delete:** Delete the selected row.
- **Delete multiple:** Delete the rows that have been ticked.
- **Save:** Save the information in the input window.
- **Export Excel:** Export the existing list to an Excel file.

> A transaction type cannot be deleted once a receipt/issue/transfer/adjustment slip uses it; the system will block the action. Once a type has generated transactions, some fields are locked to preserve data integrity.

### Standard transaction groups

- **R1–R4:** Receipt (R1 purchase receipt, R2 receipt from production, R3 other receipt, R4 return to vendor).
- **S1–S4:** Issue (S1 issue RM for production, S2 sales issue, S3 other issue, S4 sales returns).
- **TS:** Stock transfer. **LM:** LOT change. **AJ:** Inventory adjustment.

### Movement types in use

**Purchase receipt (R1)**

- R101 — Purchase receipt
- R102 — Outsourcing
- R103 — Free receipt from vendor
- R104 — Receipt to replace NG goods
- R105 — Receipt of RM for outsourcing
- R106 — Scrap receipt from subcontractor
- R111 — Purchase receipt (import) — *default, posts to accounting*
- R113 — Free receipt from vendor (import) — *posts to accounting*

**Receipt from production (R2)**

- R201 — Receipt from production — *default*

**Other receipt (R3)**

- R301 — Receipt of consumables issued to production back to warehouse
- R302 — Receipt of RM issued to production back to warehouse
- R303 — Other receipt — *default*
- R304 — Receipt from dismantling
- R305 — Additional LOT receipt

**Return to vendor (R4)**

- R401 — Return to vendor (offset payables) — *default*
- R402 — Return goods (awaiting replacement)

**Issue RM for production (S1)**

- S101 — Issue RM for production — *default*

**Sales issue (S2)**

- S201 — Sales issue — *default*
- S202 — Replacement issue (exchange NG goods)
- S203 — Sample issue (with receivables)
- S204 — Issue goods received for outsourcing — *posts to accounting*
- S205 — Scrap sales issue — *posts to accounting*

**Other issue (S3)**

- S301 — Consumables issue — *default*
- S302 — Additional RM issue for production
- S303 — Issue for destruction
- S304 — Issue for dismantling
- S305 — Other issue
- S306 — Sample issue

**Sales returns (S4)**

- S401 — Sales return (awaiting replacement)
- S402 — Sales return (offset payables) — *default*

**Stock transfer (TS)**

- TS01 — Physical stock transfer — *default*
- TS02 — Stock transfer (Inspection → Passed)
- TS03 — Stock transfer (Passed → Inspection)
- TS04 — Stock transfer (Passed → Failed)
- TS05 — Stock transfer (Failed → Passed)
- TS06 — Return to subcontractor (awaiting replacement)
- TS07 — Receive from subcontractor (replacement goods)
- TS08 — LOT box change
- TS09 — Item code change
- TS10 — Lot No change

**LOT change (LM)**

- LM01 — LOT No change (ERP) — *default*

**Inventory adjustment (AJ)**

- AJ01 — Increase adjustment from stock count — *default*
- AJ02 — Decrease adjustment from stock count
- AJ03 — (A) Quantity adjustment — *no costing, no GL posting*
- AJ04 — (A) Amount adjustment — *no costing, GL posting*

> **Note:** A transaction group can have multiple types but only one **default** type (auto-selected when creating a slip). The **Post to accounting** flag determines whether that document type generates GL entries. The accompanying account mapping is set in **Item Group Configuration** (by item group + warehouse + transaction type).
