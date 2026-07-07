# Closing Entry Declaration (Closing Entry Declaration)

**When to use:** Declare period-end closing entries (for example, closing revenue and expenses to the business results account 911, closing profit/loss 911→421) so the system automatically generates the entries when closing is run.

<figure><img src="../../.gitbook/assets/gl-khai-bao-but-toan-ket-chuyen.png" alt=""><figcaption></figcaption></figure>

To declare a closing entry:

1. Go to **Menu → Accounting → Closing Entry Declaration**.
2. Click **Add new**, and declare each closing line consisting of: **Source account (From)**, **Target account (To)**, **Sign (AmtType +/−)** and **execution step/order (Step)**.
3. Click **Save**.

- **Main fields:** Closing code, Source account, Target account, Sign (+/−), Execution order (step).

### Closing entry pairs being declared

| From | → To | Sign | Step | Content |
|---|---|---|---|---|
| 5212 | 5112 | D | 1 | Transfer sales deductions |
| 511 | 911 | C | 2 | Transfer sales revenue |
| 515 | 911 | C | 2 | Transfer financial revenue |
| 621 | 1541 | D | 2 | Transfer direct materials cost |
| 622 | 1541 | D | 2 | Transfer direct labor cost |
| 627 | 1541 | D | 2 | Transfer manufacturing overhead cost |
| 632 | 911 | D | 2 | Transfer cost of goods sold |
| 635 | 911 | D | 2 | Transfer financial expenses |
| 641 | 911 | D | 2 | Transfer selling expenses |
| 642 | 911 | D | 2 | Transfer administrative expenses |
| 711 | 911 | C | 2 | Transfer other income |
| 811 | 911 | D | 2 | Transfer other expenses |
| 911 | 4212 | C | 3 | Transfer to determine business results |

The system runs closing in the exact **step order (Step)**: step 1 first, then step 2 (revenue/expenses to 911, production costs to 1541), and finally step 3 closing profit/loss 911 → 4212.

> **As configured by this organization:** The table above reflects the current configuration; the organization adjusts/adds account pairs to suit its accounting policy.
