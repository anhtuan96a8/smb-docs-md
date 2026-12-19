# System Settings

### Company Information Setup

**Applicable operation:** Declare company information such as company name, address, Tax Identification Number (TIN), logo, fiscal year, and costing method. This is a required setup when starting to use the software or when changing the working fiscal year.

![](.gitbook/assets/general-setup-17.png)

![](.gitbook/assets/general-setup-18.png)

To set up company information, proceed as follows:

The screen has 3 tabs: **General Info**, **Bank and FX accounts** and **Signers and titles**.

1. On **General Info**, enter **Company Name**, **English name**, **Address**, **Tax Code** and other basic information.
2. Select the working **Fiscal Year**.
3. Select the **Inventory costing** method that matches the company's business model.
4. On **Bank and FX accounts**, enter the company bank account and select the exchange difference accounts (515, 635, 413).
5. Click **Save** to complete.

- **Function buttons and options:**
  - Save: Record company information, fiscal year, and costing method.
  - Select logo/image: Update the logo used on printed forms, reports, or vouchers if shown on the screen.
  - Fiscal Year: Determines the working data year and affects voucher lookup and opening balances.
  - Finished Goods Costing Method: Selects the inventory/costing method applied by the company.

> **System validation on Save:** Company name, fiscal year, and required information must not be blank. Do not change the fiscal year while other users are entering vouchers.

| Operation | Guidance |
|----|-----|
| **Year for carrying forward ending balances** | To carry forward opening balances for 2025, set the fiscal year to 2024. |
| **Search vouchers by fiscal year** | To search vouchers from 2020, set the fiscal year to 2020; vouchers from that fiscal year to the current year will be displayed. |

| Code | Method | Description |
|----|-------------|-------|
| **AVRG** | Weighted Average Cost | Issue cost is calculated from the average unit cost of inventory in the period. |
| **SPEC** | Specific Identification | Tracks and costs each lot, serial, or specific item separately. |
| **FIFO** | First In First Out | Items received first are issued first. |
| **SELLING PRICE** | Selling Price | Calculates cost based on the selling price configured for goods. |
| **SIMPLE METHOD** | Simple Method | Basic costing method for simple management models. |
| **COEFFICIENT** | Coefficient Method | Allocates and calculates costs by conversion coefficients between products. |
| **BOM** | Bill of Materials (BOM) | Calculates cost based on material, labor, and overhead norms in the BOM. |

> **Note:** This is the working **fiscal year** setup in company information. Period-end closing is performed in **GL -> Processing -> Period-End Closing**.

#### Accounting regime (Circular 99 / Circular 133)

The **Accounting regime** box on the **General Info** tab selects the regime the company follows:

- **Circular 99/2025** (default).
- **Circular 133/2016 (SMEs)**. With this regime, also choose the **FS form** of the statement of financial position: **B01a-DNN** or **B01b-DNN (current / non-current)**.

Click **Save**. SmartBooks asks for confirmation, then switches to the new regime:

- The chart of accounts (summary and detail accounts) and account use by module. Accounts that exist in both regimes keep the permissions already set.
- Financial statement setup and print templates: financial position (B01a/B01b-DNN), income statement (B02-DNN), cash flow statement (B03-DNN), form numbers and titles on printouts.
- Default accounts in the master lists (tax codes, item classes, asset groups, reason codes...) are changed to the matching account of the new regime, for example 33331 to 3333 and 1562 to 156. Accounts with no match are listed in the message after saving so you can fix them by hand.

![](.gitbook/assets/company-regime-01.png)

After the switch, log in again so every screen uses the new regime.

> **Note:** The accounting regime can only be changed while the data has no vouchers and no opening balances; after that the **Accounting regime** box is read-only. Switching between B01a-DNN and B01b-DNN works at any time, and the line mapping you edited for each form is kept.

#### Titles and signers on vouchers and reports

The **Signers and titles** tab controls the signature block printed on vouchers and reports.

![](.gitbook/assets/company-signers-01.png)

1. Choose the print language (Vietnamese, English, Korean, Chinese, Japanese, Khmer).
2. Edit the printed title, the second line and the signer's name for each position. Leave the name empty to sign by hand.
3. Check the preview at the bottom.
4. Click **Save**. The restore-default button brings back the original titles.

---

### Change Password

**Applicable operation:** Use when a user needs to change the login password for account security.

![](.gitbook/assets/general-setup-19.png)

To change the password:

1. Enter the **Current Password**.
2. Enter the **New Password**.
3. Re-enter **Confirm Password**.
4. Click **OK** to complete.

![](.gitbook/assets/general-setup-20.png)

> **System validation:** The current password must be correct, and the new password must match the confirmation password.

---

### Access Permission

**Applicable operation:** Administrators configure access permissions by user, screen, module, and function. Each user belongs to a group; when permissions are saved, the system may ask whether to synchronize the same permission set to the group.

#### Create a User

![](.gitbook/assets/general-setup-01.png)

1. Enter **User ID** or press **F3** to search for an existing user.
2. Fill in **User Name**, **Phone**, **Location**, and **Email**.
3. Set the password for the new account.
4. Click **Save**.

![](.gitbook/assets/general-setup-02.png)

> **System validation:** User ID must be unique, and required information such as user name and password must be entered.

#### Module Access Permission

![](.gitbook/assets/general-setup-03.png)

![](.gitbook/assets/general-setup-04.png)

1. Enter the user or press **F3** to select the user.
2. Tick the modules to grant access, such as GL, AP, AR, CA, or IN.
3. Click **Save**.

> **Example:** A warehouse staff member may be allowed to access Inventory Management but only view inventory reports, without permission to add, edit, or delete stock vouchers.

#### Detailed Function Permission

![](.gitbook/assets/general-setup-05.png)

1. Press **F3** to select the user.
2. To inherit an existing permission set, choose the source user in **Copy Permission From** and click the copy button.
3. Tick or untick permissions such as View, Add, Delete, Edit, Copy, Print, Import, Export Excel, Post, and Unpost.
4. Click **Save**.

![](.gitbook/assets/general-setup-06.png)

- **Detailed permissions:**
  - View: Open the screen and view data.
  - Add/Edit/Delete/Copy: Create, modify, remove, or duplicate records based on system rules.
  - Print/Export Excel/Import: Print reports, export grids, or import bulk data.
  - Post/Unpost: Change voucher status between unposted and posted.

> **Note:** After changing permissions, the user must log out and log in again. Grant permissions according to the least-privilege principle.

---

### Deleted Voucher List

**Applicable operation:** Administrators review vouchers or journal entries deleted during a selected date range for transparency and internal control.

1. Enter **From Date / To Date**.
2. Click **View Grid** to load deleted vouchers.

![](.gitbook/assets/general-setup-07.png)

---

### Import Data from Excel

**Applicable operation:** Import voucher data in bulk from Excel into each accounting module.

![](.gitbook/assets/general-setup-08.png)

1. Go to **Import -> Import from Excel**.
2. Select the target module, such as GL, AP, AR, Cash Receipt, Cash Payment, Inventory In, or Inventory Out.
3. Click **Template File** to download the latest Excel template.
4. Tick **Input VAT** only when importing input VAT data.
5. Select the prepared Excel file.
6. Click **Read Excel File** to load and validate the data.
7. Review the **Error/Warning Information** column and highlighted cells.
8. Correct the data, then click **Import Data** when there are no blocking errors.

![](.gitbook/assets/general-setup-09.png)

- **Red rows:** Blocking errors. The file cannot be imported while any red row remains.
- **Yellow rows:** Warnings. The file may still be imported, but users should review carefully.
- **Editing on the grid:** You can correct data directly on the grid (date, amount, account…) instead of fixing the Excel file and reading it again. After an edit, the system checks again and updates the colors and the **Error/Warning Information** column; that column itself cannot be edited.
- Imported vouchers are saved in **Hold** status and must be posted separately.
- Data is written **in batches of 500 vouchers** (GL, offset, cash/bank, receivable, payable, inventory in, inventory out, transfer) and the progress bar updates continuously. If a voucher fails part-way, the batches already written are kept and **removed from the grid**, the batch being written is cancelled, and the screen stays open so you can fix the error and click import again for the remaining lines. **Do not read the old Excel file again**, otherwise the vouchers already saved would be created a second time.
- Payable / Receivable: the **Payment Terms** and **Payment Date** columns in the file are kept as they are. If **Payment Date** is left blank, the software calculates it from **Payment Terms**.

> **System validation:** The system checks module, template structure, accounts, customers, vendors, employees, items, warehouses, units of measure, tax codes, voucher number, voucher date, accounting period, and posting status before importing.

---

### Adjust Posted Vouchers

**Applicable operation:** Unlock posted vouchers in a selected module and return them to **Unposted** status so users can correct information.

![](.gitbook/assets/general-setup-10.png)

1. Select the **Module**.
2. Filter by **Accounting Period** or **Fiscal Year**.
3. Tick the vouchers to adjust.
4. Click **Process**.

![](.gitbook/assets/general-setup-11.png)

> **Note:** Only authorized users can adjust posted vouchers. Check related modules before unlocking to avoid ledger differences.

---

### Delete Vouchers

**Applicable operation:** Delete vouchers in bulk by module, usually for incorrect or test data.

![](.gitbook/assets/general-setup-12.png)

1. Select the **Module**.
2. Filter by **Accounting Period** or **Fiscal Year**.
3. Tick the vouchers to delete.
4. Click **Execute / Process**.

![](.gitbook/assets/general-setup-13.png)

> **Warning:** Deleted vouchers cannot be restored. Back up data before bulk deletion.

### Change / Merge Master Codes

**Applicable operation:** A customer, vendor or item code was created wrongly, or one object has two codes. Open it from the **Un-release, Delete voucher** menu → **Change / Merge Master Codes**.

![](.gitbook/assets/util-mastercode-01.png)

1. Select the **Code type** (Customer, Vendor, Item / Material) and the **Fiscal year**; enter the **Reason**.
2. Enter the **Old code** and **New code** in the grid. A new code that does not exist yet means **rename**; an existing one means **merge**.
3. Click **Check** to see how many voucher lines will change.
4. Click **Execute**.

- Only the opening balances and transactions of the selected year change; earlier years keep the old code.
- It is blocked if the year has a locked month.
- Merging items requires the same unit of measure.
- An old code that is no longer used in any year is removed from the list.
- The **History** tab shows past changes.

---

### Configuration: Decimal Places

**Applicable operation:** Configure automatic voucher numbering and decimal places for quantity, unit price, amount, or exchange rate.

![](.gitbook/assets/general-setup-14.png)

![](.gitbook/assets/general-setup-15.png)

> **Note:** Decimal configuration affects vouchers and should be set before entering production data.

---

### Language

**Applicable operation:** Switch the interface language. SmartBooks supports Vietnamese, English, Korean, Chinese, Japanese, and Khmer.

![](.gitbook/assets/general-setup-16.png)

1. Open **Language**.
2. Select the language.
3. Confirm the change.
4. Log out and log in again.

> **Note:** Changing the language only changes interface labels; it does not change accounting data.
