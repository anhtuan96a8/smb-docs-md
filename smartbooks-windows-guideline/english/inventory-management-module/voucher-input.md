# 6.2 Voucher Input

#### Warning when issuing more than stock on hand

**When to use:** When you save a voucher that reduces stock and the quantity issued is greater than the quantity on hand, SmartBooks warns you first so you can check the voucher, instead of finding negative stock later when running reports.

It applies to: **Items released for production**, **Items released for sales**, **Other issue**, **Stock transfer**, **Return purchasing order** and **Adjustment Transaction** (decrease lines).

![](../.gitbook/assets/in-input-stockwarn-01.png)

1. Click **Save** on the voucher.
2. If any item exceeds the stock on hand, the **Warning** box lists each item with its site, the quantity **on hand** as of the voucher date, the quantity to **issue** and the quantity **short**. Up to 15 items are shown; the rest appear as "... and N more item(s)".
3. Choose **No** to go back and correct the quantity, or **Yes** to save the voucher anyway.

* **How stock is calculated:** per **Item + Site**, up to the end of the voucher date, in the same way as the **Receipt/Issue/Balance** report. Several lines with the same item and site on one voucher are added together; the voucher you are editing is not counted twice.
* The warning is only a reminder and does not block saving. After **importing from Excel**, SmartBooks only reports the items short of stock and does not ask again.

---

#### a) Input raw material data

![](<../.gitbook/assets/in-put-01.png>)

* This form is used to input data of purchased raw material, goods, and tools.
* There are three tabs for data input:
* _General information:_ Key in item ID, quantity, unit price, tax.
* _Other expenses:_ Key in other expenses related to purchasing items. User needs to take in the purchasing expenses which already recorded in the AP module.
* _Expense allocation:_ Allocate purchasing expense into an item’s input unit price.
* On the _Other expenses_ tab, press **F3** to pick the expense vouchers. The F3 list includes:
  * Posted payable invoices (AP) that have a debit line on an **allocation-pending account**.
  * Posted **General Journal vouchers (GL)** and **payment vouchers** that debit those accounts (amount = debit − credit of the voucher on that account). The **Source** column shows AP, GL or CA.
  * A voucher that has been fully allocated is not listed again, even if the invoice's lot number has changed. To see which invoices are not fully allocated yet, open the report **Unallocated Purchase Cost Invoices** (see 6.4 Reports).
* Allocation-pending accounts are set by each company (default 1526, 1536, 1562, 1566 and their sub-accounts). Change them with the **Pending accounts** button of that report.
* **Expense vouchers that have been allocated:** to keep the allocation figures correct, SmartBooks blocks the following on a voucher that has already been allocated to a receipt voucher:
  * Payable invoice (AP): cannot be edited or deleted.
  * General Journal voucher (GL) and payment voucher: cannot be deleted; **Unpost** asks for confirmation; cannot be saved if debit − credit of the allocation account is lower than the amount already allocated.

**Import tax (Import tax tab):**

![](../.gitbook/assets/in-input-importtax-01.png)

1. On the detail grid, **leave the tax code blank** on lines with import VAT (including the 0% code). Enter the **customs declaration number** as the line's invoice no. and the **declaration date** as its invoice date.
2. Open the **Import tax** tab (available even before the voucher is saved), enter the **Customs exchange rate**, **Import duty %**, **Special consumption %** and **VAT code**. If anti-dumping duty or environmental tax applies, or you need to see the tax accounts or foreign currency amounts, click the **Choose columns** icon at the top-left corner of the grid (see *Choose columns on grids* in Hotkeys and common actions) to show the extra columns.
3. If a declared tax amount differs from the calculated amount, type over it (the cell turns yellow); click **Recalculate taxes** to discard typed amounts.
4. Click **Save**, then post the voucher.

* Import duty, anti-dumping duty, special consumption tax and environmental protection tax are **added to the receipt cost**; import VAT is posted Dr 1331 / Cr 33312 and appears on the input VAT schedule after posting.
* Do not use it together with the old method (the **Import tax** box, or a line with the import tax code) — the voucher cannot be saved. If the **Allocation of Expenses** tab already allocates the import tax of the same declaration, do not enter it again on this tab, so it is not counted twice.

> **Example:** Raw material receipt voucher for customs declaration 107000000101, booking exchange rate 25,845, customs exchange rate 25,900.
>
> | Line | Goods | Amount (VND) | Taxable value | Import duty | Import VAT | Receipt cost |
> |---|---|---|---|---|---|---|
> | 1 | 500 m2 × 7.33 USD | 94,721,925 | 94,923,500 | 3% = 2,847,705 | 10% = 9,777,121 | 97,569,630 |
> | 2 | 1,000 m2 × 3.80 USD | 98,211,000 | 98,420,000 | 5% = 4,921,000 | 8% = 8,267,280 | 103,132,000 |
>
> Receipt cost = amount + import duty (plus anti-dumping duty, special consumption tax and environmental protection tax, if any). Import VAT is not included in the receipt cost. On posting: Dr 1521 / Cr 3333: 7,768,705; Dr 1331 / Cr 33312: 18,044,401.

* The receipt cost after taxes is shown on the **Receipt/Issue/Balance** report or the **Stock Card**, not on the voucher's detail grid.
* Import from Excel: the receipt voucher template has 19 extra tax columns at the end (same as the vendor invoice, see **Import tax on vendor invoices** in the Account Payable module). On the Excel import screen, the tax columns are accepted only for raw material receipt vouchers.

#### b) Stock in finished products

![](<../.gitbook/assets/in-put-04.png>)

* This form is used to input the quantity of the finished goods.
* Choose item ID and finished goods quantity, in WIP account, user select account 154. Finished goods input unit price is automatically updated when production cost is calculated.

#### &#x20;c) Other Receipt

![](<../.gitbook/assets/in-put-07.png>)

#### &#x20;d) Return Purchasing Order

* This form is used to input data in the case of raw materials, goods, tools are returned to supplier.
* Choose Voucher which return, then adjust quantity to return. Or can input items one by one

![](<../.gitbook/assets/in-put-09.png>)

#### e) Items released for production

![](<../.gitbook/assets/in-put-12.png>)

* This form is used to input data in case raw material, and tools are issued for production.
* Select quantities issued for production, output unit price is automatically updated when production cost is calculated.

#### f) Items released for sales

![](<../.gitbook/assets/in-put-14.png>)

* This form is used in case finished goods, goods, raw material released for sales.
* Determine quantities for sales, and the output unit price is automatically updated when production cost is calculated.
* Notice: In the event that raw material is issued for sales, expense accounts must be adjusted from account 621 into the cost of goods sold account 632.

#### g) Other issue

![](<../.gitbook/assets/in-put-16.png>)

#### h) Sales return

![](<../.gitbook/assets/in-put-18.png>)

* This form is used for data input in the situation where raw material, goods, finished goods delivered back by customers.
* Select batch number of the Voucher previously inputted, made the adjustment for quantities of goods returned.

#### i) Adjustment Transaction

![](<../.gitbook/assets/in-put-19.png>)

* This form is used for adjust data ending with amount or quantity
* Example 1: Ending value of item have 0 is quantity and 1 is amount , this transaction to adjust to Ending 0 is quantity and 0 is amount ( This one maybe have in case using round formula …)
* Example 2: Ending period have difference between actual warehouse and system …

#### j) Input work-in-progress inventory.

![](<../.gitbook/assets/in-put-05.png>)

* This form is used to input the closing balance of work-in-progress inventory and equivalent completion rate.

#### k) Checks when importing vouchers from Excel

* On the **Excel Import** screen (modules **INIn - Inventory Input**, **INOut - Inventory Output**, **INTransfer - Inventory Transfer**), the system checks every voucher number in the file once before importing any line.
* _Blocking errors (red):_ the voucher is already posted (unpost it first), or it already has GL entries (remove them first). If any red line remains, nothing is imported.
* When **Import Data** is clicked, a voucher that already has related AR data (sales issues, returns) or AP data (stock receipts) shows an error and the import stops; remove the related data first.
* _Warnings (yellow):_ the voucher is in Hold status (its existing data will be overwritten), or the month/year in the voucher number does not match the voucher date. The import can continue.
* Read the **Error/Warning information** column for the reason on each line.
* You can edit data directly on the grid (date, quantity, amount, account…) instead of correcting the Excel file and reading it again; the system checks again and updates the colors and the warning column. The **Error/Warning information** column itself cannot be edited.
* Imported vouchers are in Hold status and must be posted separately.
