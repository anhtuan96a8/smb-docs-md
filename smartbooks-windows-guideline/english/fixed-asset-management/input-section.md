# 5.2 Input Section

### Fixed Asset Addition

**When to use:** When the company purchases, receives, is gifted, or discovers surplus fixed assets that need to be recorded in the books. The FA addition voucher updates the asset master data and can simultaneously generate an Account Payable (AP) voucher if purchased from a vendor.

> **Example:** FA Code 2017FA15 — Air Compressor 1 unit, Invoice 0000381-Yujin, historical cost 251,923,600 VND, asset group 2112 (Machinery and Equipment), UOM: Set, quantity 2, depreciation months 72. Historical cost account 2112 / Accumulated depreciation 21412 / Depreciation expense 6274.

To create a fixed asset addition voucher, the user proceeds as follows:

1. Click **Add New** or press **F3** to retrieve an existing voucher.
2. Enter general information: Voucher No., Voucher Date, Accounting Period.
3. In the detail grid, enter **FA Code**, **Quantity**, **Unit Price**, and **Tax**.
4. Click **Save** — the voucher is in **Hold** status.
5. Change to **Released** to update the FA master data in the system.

- **General Information:**
  - Voucher No. / Voucher Date / Accounting Period: Automatically generated per system configuration rules.
  - Processing Status: Select Hold to retain for review or Released to update immediately.

- **Detail Grid:**
  - FA Code: Select from the declared FA master data — the system automatically displays the name and accounts.
  - Quantity / Unit Price / Tax: Enter addition value and input VAT (if applicable).

- **Purchase Cost Allocation Tab:**
  - Used to allocate costs related to FA purchase (transportation, installation, testing) into the asset's historical cost.

- **Function Buttons:**
  - Create Payable (AP): Check to simultaneously generate an AP payable voucher.
  - Save / Copy / Add New / Delete / Close: Standard operations.

- **Operational Notes:**
  - When changing to **Released**, the system updates the FA master data and the voucher cannot be modified — corrections require an adjustment voucher.
  - FA purchase costs (transportation, installation) should be allocated in the "Purchase Cost Allocation" tab to calculate the correct historical cost.
  - If "Create Payable (AP)" is checked, ensure the vendor is already declared in the master data.

> **Note:** FA addition vouchers affect both the FA module (asset master data) and AP module (payable). After posting, the asset will appear in the monthly depreciation calculation.

---

### Fixed Asset Cost Adjustment

*(Formerly the "Fixed Asset Revaluation" screen.)*

**When to use:** To increase or decrease the cost of a fixed asset in use after an upgrade or major repair, a revaluation approved by the competent authority, or a capital contribution / split. The software posts the entry and recalculates depreciation for the following months.

> **Example:** An air compressor is upgraded; the upgrade cost collected on account 2412 is 30,000,000 VND. Create a voucher with reason **Upgrade, major repair**, adjustment amount 30,000,000 VND, and pick the upgrade service purchase as the source document. On release: Dr 2112 / Cr 2412 30,000,000 VND; the machine's cost and net book value increase by 30,000,000 VND and later depreciation is based on the new net book value.

To create a cost adjustment voucher, the user proceeds as follows:

1. Click **New**, enter **Date**, **Voucher No.** and **Description**.
2. Select the **Reason**:

| Reason | Default offset account | Entry for an increase (reversed for a decrease) |
|--------|------------------------|-------------------------------------------------|
| Upgrade, major repair | 2412 | Dr cost account / Cr 2412 |
| Revaluation | 412 | Dr cost account / Cr 412 |
| Capital contribution, split | 711 for an increase, 811 for a decrease | Dr cost account / Cr 711 (decrease: Dr 811 / Cr cost account) |

3. In the detail grid, select the **Asset ID**. The software shows cost, accumulated depreciation, net book value and remaining months **as at the voucher date**.
4. Enter the **Adjustment Amount**: positive to increase, negative to decrease. To extend or shorten the depreciation period, also enter **Adjustment Months** (e.g. 12 adds 12 months, -6 removes 6 months).
5. Check **New Cost**, **New Net Book Value** and **New Remaining Months** before saving.
6. Set **Handling** to Released and click **Save** (or Ctrl+S).

- **Offset Account:** filled in automatically from the reason and the sign of the amount. You can pick another account; an account you choose yourself is kept when the reason changes.

- **Source Documents (reason Upgrade, major repair only):**
  - Click **[...]** in the **Source Documents** cell to pick the vouchers that collected the upgrade cost (account 241). Several vouchers can be picked, each partly.
  - On release, the part taken from source documents is credited to each document's own account; the rest is credited to the offset account.
  - The adjustment amount is raised to the source document total if it is lower. Click **[x]** to remove them all; double-click the cell to see the list.
  - A document already fully used by another asset card or voucher cannot be picked again.

- **Function buttons:**
  - **Unrelease:** returns the asset card to its figures before the voucher and removes the entry, so the voucher can be edited.
  - **Delete:** a released voucher is unreleased, then deleted.
  - **Export Grid:** exports the detail grid to Excel.
  - From the general ledger / ledger detail, double-click the entry line to open the voucher.

- **Operational Notes:**
  - Only the **cost** is adjusted, not accumulated depreciation. For partial dismantling use the **Asset & Tool Write-off** screen.
  - If depreciation has already been calculated for months after the voucher date, the voucher cannot be released: delete depreciation for those months, release the adjustment, then recalculate depreciation.
  - Release is also blocked when the month is closed, the asset has been disposed of, the net book value would become negative, or the asset still has value but no depreciation months left.
  - Changing only the months without an amount is not allowed (except for an asset whose cost was adjusted before).
  - Monthly depreciation afterwards = new net book value / new remaining months.

> **Note:** This screen is for fixed assets only. Released adjustment vouchers are included in the fixed asset check of the **Period-end Check** screen, so the cards and the ledger stay in agreement.

---

### Asset & Tool Write-off

*(Formerly the "Fixed Asset Disposal" screen.)*

**When to use:** When a fixed asset or tools/supplies is disposed of, sold, partly dismantled, or removed from the books due to expiration of useful life, irreparable damage, or no longer needed. The system automatically calculates the residual value and records disposal gain/loss. To increase or decrease the cost of an asset still in use (upgrade, revaluation), use the **Fixed Asset Cost Adjustment** screen.

> **Example:** Dispose of old printer — historical cost 15,000,000 VND, accumulated depreciation 12,000,000 VND, residual value 3,000,000 VND. Sold for 2,000,000 VND → Disposal loss 1,000,000 VND.

![](../.gitbook/assets/fa-input-01.png)

To create a write-off (disposal) voucher, the user proceeds as follows:

1. Click **Add New** to create a disposal voucher.
2. Enter **Voucher No.**, **Voucher Date**, **Accounting Period**.
3. Select **Processing Status**, **Asset Type**, **Currency / Exchange Rate**.
4. Enter **Customer** (if selling), **Revenue-Expense Account**, and **Description**.
5. In the detail grid, select **Asset Code** — the system automatically displays asset information.
6. Click **Save** to complete.

- **General Information:**
  - Voucher No. / Voucher Date / Accounting Period / Document No.: Automatically generated per configuration rules.
  - Processing Status: Select Hold or Released.
  - Asset Type: Select Fixed Asset or Tools.
  - Currency / Exchange Rate: Default VND, rate 1.00.
  - Customer: Select customer if selling the asset.
  - Revenue-Expense Account: Disposal revenue-expense accounts (e.g., Account 711 – Other Income, Account 811 – Other Expenses).
  - Description (VN/EN): Describe the reason for disposal.

- **Detail Grid:**
  - Asset Code: Select the asset to be disposed — the system automatically displays: asset name, account, quantity, historical cost, accumulated depreciation, residual value, and monthly depreciation amount.

- **Function Buttons:**
  - Print Preview / Export Excel: Preview or export data to Excel file.
  - Add New / Save / Delete / Close: Standard operations.

- **Operational Notes:**
  - Disposed assets will be removed from the depreciation schedule starting from the accounting period of the disposal voucher.
  - The difference between disposal income and residual value is recorded in Account 711 (gain) or Account 811 (loss).
  - An FA disposal report should be prepared before recording in the software.

> **Note:** Disposal vouchers affect the FA master data (asset decrease), the accounting ledger (disposal journal entry), and FA reports. Ensure the accounting period is open before processing.
