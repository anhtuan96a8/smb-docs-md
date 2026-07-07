# Fixed Asset Revaluation

**When to use:** Adjust the original cost or net book value of a fixed asset / tools & supplies according to a revaluation decision (market price change, upgrade, or as required by a state authority). The difference is recorded as a revaluation entry to the general ledger.

<figure><img src="../../.gitbook/assets/fa-danh-gia-lai-tai-san.png" alt=""><figcaption></figcaption></figure>

### Revaluation steps

1. Go to **Menu → Accounting → Fixed Asset → Fixed asset revaluation**. Click **New**.
2. Enter the **Document date** and **Period** (within the open period).
3. Select the **Asset** to be revalued (F3). The system displays the current values (original cost, accumulated depreciation, net book value).
4. Enter the **Revaluation value** (new original cost / net book value). The system determines the **difference**.
5. Click **Save**, then **Post (Rlsed)** to record the revaluation entry.

### Field explanations

- **General information:** Document number, Date, Period.
- **Asset grid:** Asset code/name, Old value (original cost / net book value), Revaluation value, Difference.

### Function buttons (web interface)

**New**, **Save**, **Post** (Rlsed), **Unrelease**, **Delete**, **Print**, **Close**.

> **Note:**
> - Revaluation changes the original cost / net book value and **affects the depreciation amount of subsequent periods**.
> - The revaluation entry is transferred to the general ledger after Post; to adjust it you must Unrelease first.

> **Accounting entries:** The difference is recorded to the **revaluation account declared on the asset (the Revaluation account field of the fixed asset)**. If the revaluation is an **increase**: debit the original cost account / credit the revaluation account; if a **decrease**, reverse the entry. The entry is posted per asset when Post is clicked.

> **Organization-specific configuration:** The revaluation account (commonly account 412 — Asset revaluation difference) is declared by the organization on the asset / fixed-asset group master data according to its accounting policy.
