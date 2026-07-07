# Calculate Allocation Expense

**When to use:** At the end of each month, allocate prepaid expenses (tools & supplies, prepaid insurance, prepaid rent...) into the expenses of the period. The system picks up the declared items, calculates the allocation amount using the straight-line method (original cost ÷ number of allocation months), saves the voucher, and posts the entry to the general ledger.

<figure><img src="../../.gitbook/assets/fa-phan-bo-chi-phi.png" alt=""><figcaption></figcaption></figure>

### Allocation steps

1. Go to **Menu → Accounting → Fixed Asset → Allocate prepaid expenses**.
2. Click **New**. The system sets the **Period** = current month, auto-generates the **Voucher number**, and auto-fills the **Description**.
3. Check the **Voucher date** and the **Period** to be allocated.
4. The system displays the **list of prepaid expense items eligible** for allocation in the period (value, accumulated allocation, allocation in the period, remaining).
5. **Tick** the items to be allocated.
6. Click **Save** — it both saves the allocation voucher **and posts the entry** to the general ledger (there is no separate Post step).

- **Allocation item grid:** Code, Item name, Value, Accumulated allocation, **Allocation in the period**, Remaining, selection checkbox.
- **Function buttons (web):** New, **Save** (save + post), Export Excel, Close.

> **Note:**
> - The allocation entry posts **Debit the expense account (627/641/642) / Credit account 242** according to the expense item's declaration.
> - The item is declared in the **Allocation expense list**; tools & supplies (CCDC) may have a separate allocation screen.
> - Allocated vouchers are managed in the allocation voucher list; to recalculate, the voucher of that period must be removed first.
