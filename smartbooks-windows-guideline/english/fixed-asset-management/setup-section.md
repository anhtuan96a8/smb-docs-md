# 5.1 Setup Section

### Fixed Asset Group Maintenance

**When to use:** To classify fixed assets by group for management and depreciation calculation in accordance with regulations. Each FA group is assigned default accounting accounts, which automate journal entries for asset additions, depreciation, and disposal.

> **Example:** Register group "Machinery and Equipment" — Historical cost account 211, Accumulated depreciation account 2141, Depreciation expense account 6274.

![](../.gitbook/assets/fa-setup-03.png)

To register a fixed asset group, the user proceeds as follows:

1. Click **Add New** to create an FA group.
2. Enter **Group Code** and **Group Name** in Vietnamese and English.
3. Select the corresponding accounting **Account** for the group.
4. Click **Save** to complete.

- **Field Descriptions:**
  - Group Code: Unique identifier for the FA group (e.g., MM – Machinery, PT – Vehicles).
  - Group Name (VN/EN): Descriptive name in Vietnamese and English.
  - Account: Historical cost account assigned to the group (e.g., Account 211, Account 213).

- **Function Buttons:**
  - Copy: Create a duplicate from the current group.
  - Add New / Save / Delete / Close: Standard operations.

> **Note:** FA groups are the basis for the system to assign default accounts when recording asset additions. Groups should be fully declared before entering detailed FA master data.

---

### Fixed Asset Maintenance

**When to use:** To register detailed management information for each fixed asset in the company: identification details, historical cost, depreciation period, and accounting accounts. This is the core master data for monthly depreciation calculation and FA reporting.

> **Example:** Register FA "Ricoh MP3055 Photocopier" — Historical cost 45,000,000 VND, depreciation 60 months, Historical cost account 2111, Accumulated depreciation account 21411, Depreciation expense account 6424.

![](../.gitbook/assets/fa-setup-01.png)

To register a fixed asset, the user proceeds as follows:

1. Click **Add New** to create an FA record.
2. Enter basic information: Code, Asset Name, Group, Quantity, Historical Cost.
3. Enter depreciation information: Number of depreciation months, Start date.
4. Declare accounting accounts for the asset.
5. Click **Save** to complete.

- **Basic Information:**
  - Code / Asset Name: Unique identifier and full name of the FA.
  - Asset Group: Select from the pre-declared FA group list.
  - Unit / Quantity: Unit of measurement and asset quantity.
  - Purchase Date: Date of purchase or date put into service.
  - Historical Cost: Total asset value (including purchase, transportation, and installation costs).
  - Serial Number / Brand / Model / Origin: Equipment identification details.

- **Depreciation Information:**
  - Depreciation Months: Useful life period per regulations (e.g., 36, 60, 120 months).
  - Start Date: Depreciation start date — the system automatically calculates the **End Date**.
  - Prior Depreciation Date / Amount / Months: Enter if the asset has prior period depreciation (mid-period data entry).

- **Accounting Accounts:**
  - Historical Cost Account: Account recording original value (e.g., Account 211).
  - Accumulated Depreciation Account: Account recording accumulated depreciation (e.g., Account 2141).
  - Depreciation Expense Account 1 & 2: Depreciation expense accounts with allocation % if allocated to multiple departments.
  - Revaluation Account / Disposal Gain-Loss Account: Accounts used for revaluation or FA disposal.
  - Cost Center / Job / Profit Center: Select corresponding allocation codes for management purposes.

- **Function Buttons:**
  - Export Grid / Import Data: Export data to Excel or import data from external file.
  - FA Card: Print or export the asset card.
  - Save / Copy / Add New / Delete / Close: Standard operations.

- **Operational Notes:**
  - Historical cost must include all costs related to bringing the asset into ready-to-use condition (per VAS 03 Standards).
  - If depreciation expense is allocated to multiple departments, enter % at Depreciation Expense Account 1 and 2 so that the total equals 100%.
  - When importing data from Excel, ensure the FA group code already exists in the master data.

> **Note:** After registration, the FA will be included in the monthly depreciation calculation at **Processing → Calculate FA Depreciation**.

---

### Allocation of Prepaid Expense

**When to use:** To track and calculate monthly periodic allocation for tools/supplies or long-term prepaid expenses — items below the FA capitalization threshold but allocated gradually into expenses (Account 242 — Prepaid Expenses).

> **Example:** Register tools "Office Furniture Set" — Historical cost 12,000,000 VND, allocation 12 months, Tools account 242, Allocation expense account 6423.

![](../.gitbook/assets/fa-setup-02.png)

To register prepaid expenses, the user proceeds as follows:

1. Click **Add New** to create a prepaid expense allocation.
2. Enter basic information: Code, Expense Name, Quantity, Historical Cost.
3. Enter allocation information: Number of allocation months, Start date.
4. Declare accounting accounts.
5. Click **Save** to complete.

- **Basic Information:**
  - Code / Expense Name: Identifier and descriptive name for the prepaid expense.
  - Quantity: Number of tools/supplies or expense units.
  - Historical Cost: Total expense value to be allocated.

- **Allocation Information:**
  - Allocation Months: Period for gradual expense allocation (e.g., 6, 12, 24 months).
  - Start Date: Allocation start date — the system automatically calculates the **End Date**.
  - Prior Allocation Date / Amount / Months: Enter if the expense has prior period allocation.

- **Accounting Accounts:**
  - Tools Account: Account recording tools/prepaid expense value (e.g., Account 242).
  - Allocation Expense Account 1 & 2: Expense accounts to be allocated, with % if allocated to multiple departments.
  - Cost Center / Job / Profit Center: Select corresponding allocation codes.

- **Function Buttons:**
  - Export Grid / Import Data: Export data to Excel or import data from external file.
  - Allocation Card: Print or export the allocation card.
  - Save / Copy / Add New / Delete / Close: Standard operations.

- **Operational Notes:**
  - Prepaid expenses use Account 242 per Circular 200 and Circular 133.
  - Allocation months should align with the actual useful life of tools or contract duration.
  - When allocating to multiple departments, total % at Expense Account 1 and 2 must equal 100%.

> **Note:** After registration, prepaid expenses will be included in the monthly allocation calculation at **Processing → Allocate Prepaid Expenses**.

---

### Fixed Asset / Tools Card Source and Put into Use

**When to use:** Link a fixed asset or tools card to posted vouchers (purchase invoices, payment vouchers, journal vouchers…) so that its historical cost matches the ledger. An asset bought and still held on account 241 is **put into use** directly on the card, and the software records the transfer entry automatically. Applies to both the fixed asset list and the prepaid expense list.

> **Example:** A machine bought for 150,000,000 VND is recorded Dr 2411 / Cr 331. After installation, pick this voucher on the card and put it into use: the software records Dr 2112 / Cr 2411: 150,000,000 VND.

Steps:

1. Register the asset card and click **Save**.
2. Open the **4. Source** tab and click **Pick vouchers**.
3. Tick the vouchers to take. To take only part of a voucher, edit the **Amount for card** column. Click **OK**.

![](../.gitbook/assets/fa-source-01.png)

4. If the voucher is still on account 241, the card is **Not in use** (no depreciation, historical cost is 0).

![](../.gitbook/assets/fa-source-02.png)

5. Click **Put into use**, enter the **Use date**, **Depreciation start** (**Allocation start** for tools) and description, then click **Put into use**.

![](../.gitbook/assets/fa-source-03.png)

6. The software creates a transfer voucher (number GT…); the card is now in use, with historical cost equal to the source total.

![](../.gitbook/assets/fa-source-04.png)

- **One voucher split across several cards:** save the cards first, select the voucher and click **Split to cards**; tick the receiving cards, then type the amounts or click **Split evenly**.

![](../.gitbook/assets/fa-source-05.png)

- **Source check:** click **Source check** to see, for each voucher, how much has been assigned, how much remains and to which cards. Double-click a line to open the voucher.

![](../.gitbook/assets/fa-source-06.png)

- **Operational Notes:**
  - Once a card is linked to vouchers, its historical cost comes from the sources and cannot be typed.
  - You cannot assign more than the voucher amount.
  - To redo, click **Cancel use** (only when the card has not been depreciated and the period is not closed). A card that is in use cannot be deleted.
  - Cards created before this feature keep the manual historical cost entry as before.

- **Other cases:**
  - **Bought and used at once (posted directly to Dr 211x / 213x):** picking the voucher is enough. The card is in use with historical cost equal to the source total. No **Put into use**, no GT voucher.
  - **Costs on 241 plus a voucher on Dr 211x:** **Put into use** transfers only the part on 241; the card's historical cost is still the total of all sources.
  - **Tools:** vouchers on Dr 153 (bought, not yet used) or Dr 242. Sources on 153 keep the card Not in use; **Put into use** posts Dr 242 / Cr 153 and allocation starts. Sources on 242 put the card in use at once. Stock receipts on Dr 153 are not listed; for tools that go through the warehouse, pick the stock issue on Dr 242.
  - **Vouchers dated before the feature start date** are not listed. Assets bought before that keep the manual historical cost entry on the card.
  - Only vouchers of the **branch you are logged in to** are listed.
  - **Vendor invoices and payment vouchers no longer update the card's historical cost** from the asset code on the voucher line. Historical cost comes from the **Source** tab (or manual entry for cards without vouchers).
  - **Unreleasing a source voucher** does not remove it from the card. Open **Source check**: lines with status **No longer in GL** need action: release the voucher again, or remove it from the card and pick a new one.
  - **Utilities → Period-end Check**, item **Asset increase without card**, lists Dr 211x / 213x vouchers not fully linked to cards.

- **Common messages:**

| Message | Cause | What to do |
|---|---|---|
| Card … not found. Save the card first. | Picking or splitting vouchers before the card is saved | Click **Save**, then try again |
| Card … was created before source tracking; vouchers cannot be linked. | Card created before the feature | Enter the historical cost on the card as before |
| Card … is already in use. Cancel use before changing sources. | Adding, removing or changing vouchers of a card in use | Click **Cancel use**, change the sources, then **Put into use** again |
| Card … has been depreciated / allocated and cannot be changed. | Depreciation / allocation already calculated, or opening accumulated depreciation / allocation entered | Sources are locked. Record any cost difference with a separate adjustment |
| Account … cannot be a source for this card type. | The voucher's debit account does not fit (assets: 241x, 211x, 213x; tools: 153x, 242x) | Pick the right voucher, or correct the account on the voucher |
| Exceeds the voucher's remaining amount. Remaining: … | The total assigned to cards is more than the voucher amount | Lower **Amount for card** / the split amounts; see **Source check** for the cards already taking it |
| Voucher … was reduced; the amount assigned to the card exceeds the GL. | The source voucher was edited down after it was linked | Set **Amount for card** to the new amount, then **Put into use** |
| The voucher is no longer in the GL (unreleased or deleted). | The source voucher was unreleased or deleted | Release the voucher again, or remove it from the card |
| Period … is closed. | The use date, or the GT voucher being cancelled, falls in a closed period | Pick a date in an open period, or reopen the period |
| Use date is required. | **Use date** left blank | Enter the use date |
| Card … has no cost account. | No cost account on the card | Set the account on the card, **Save** |
| Card … has no depreciation / allocation months. | No useful life on the card | Enter the months on the card, **Save** |
| Card … has no cost pending transfer. | **Put into use** clicked when the card has no source on 241 (tools: 153) | Not needed when sources are already on 211x / 213x (tools: 242) |
| Card … is not in use. | **Cancel use** clicked on a card without a GT voucher | Nothing to do |
| The card is in use. Cancel use before deleting. | Deleting a card in use | Click **Cancel use**, then delete |
| The Source tab shows only a "script has not been run" line | The database has not been updated for this feature | Contact support |
