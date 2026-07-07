# Fixed Asset / Tools & Supplies Disposal

**When to use:** Record the disposal, sale, or removal of a fixed asset (or tools & supplies) from the books due to the end of its useful life, damage, or no longer being needed. The system automatically calculates the net book value, writes off the original cost/depreciation, and determines the disposal gain/loss; if there is a sale, it can simultaneously generate a receivable (AR) invoice.

<figure><img src="../../.gitbook/assets/fa-thanh-ly-tai-san.png" alt=""><figcaption></figcaption></figure>

### Disposal steps

1. Go to **Menu → Accounting → Fixed Asset → Fixed asset disposal**. Click **New**.
2. Select the **disposal type:** fixed asset or tools & supplies / allocation expense.
3. Enter the **Voucher date** and **Period** (within the open period).
4. Select the **Asset** to be disposed of (F3). The system displays the **original cost**, **accumulated depreciation**, and **net book value** at the time of disposal.
5. If **selling**: enter the **selling price**, **tax**, and select the **create receivable (AR) invoice** option so the system generates the corresponding receivable voucher upon posting.
6. Check the **disposal gain/loss** determined by the system.
7. Click **Save**, then **Post (Rlsed)** to transfer the disposal entry to the general ledger.

### Field explanations

- **General information:** Voucher number, Date, Period, disposal type (asset / tools & supplies).
- **Disposal asset grid:** Asset code/name, Original cost, Accumulated depreciation, Net book value, Selling price (if sold), Tax, Gain/loss.
- **Option:** Create receivable (AR) invoice when selling.

### Function buttons (web interface)

**New**, **Save**, **Post** (Rlsed), **Unrelease**, **Delete**, **Print**, **Close**. Posted vouchers are managed in the **Disposal voucher list**.

> **Note:**
> - Disposal entry: record **the reduction of original cost (Credit account 211/213)**, **the reduction of depreciation (Debit account 214)**, the net book value is charged to expense, and record the **disposal gain/loss (account 711/811)**.
> - If **Create receivable invoice** is enabled, the system generates an AR voucher for the sale upon posting.
> - After disposal and posting, the asset **stops being depreciated**. To adjust it you must Unrelease first.
