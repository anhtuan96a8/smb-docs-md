# Calculate Depreciation

**When to use:** At the end of each month, depreciate the fixed assets in use. The system automatically lists the assets eligible for depreciation in the period, calculates the depreciation amount using the straight-line method (based on the original cost and the declared number of depreciation months), saves the depreciation voucher, and posts the entry to the general ledger.

<figure><img src="../../.gitbook/assets/fa-tinh-khau-hao.png" alt=""><figcaption></figcaption></figure>

### Depreciation steps

1. Go to **Menu → Accounting → Fixed Asset → Calculate depreciation**.
2. Click **New**. The system sets the **Period** = current month, auto-generates the **Voucher number** (prefix "KH"), and auto-fills the **Description** in the form "Fixed asset depreciation month/year".
3. Check the **Voucher date** and the **Period** to be calculated.
4. The system displays the **list of assets eligible for depreciation** in the period (original cost, accumulated depreciation, depreciation for the month, net book value).
5. **Tick** the assets to be depreciated (or tick the header checkbox to select all).
6. Click **Save**. The Save button both saves the depreciation voucher **and posts the depreciation entry** to the general ledger (there is no separate Post step).

- **General information:** Voucher number (prefix KH), Voucher date, Period, Description (auto-filled).
- **Asset grid:** Asset code, Name, Group, Original cost, Accumulated depreciation, **Depreciation for the month**, Net book value, selection checkbox.
- **Function buttons (web):** New, **Save** (save + post), Export Excel, Import data (if applicable), Close.

> **Note:**
> - The depreciation entry posts **Debit the expense account (627/641/642) / Credit account 214** according to the fixed asset group's default accounts.
> - Saved (posted) depreciation vouchers are managed in the **Depreciation voucher list**; to recalculate, the depreciation voucher of that period must be removed first.
> - Depreciation is only calculated when the asset has fully declared original cost and number of depreciation months; assets that are fully depreciated or already disposed of no longer appear in the list.
