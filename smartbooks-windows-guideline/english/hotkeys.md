# Hotkeys and icons are used on the Smartbooks System

**Hotkeys**

**F3:** Search

**F5:** Refresh

**CTRL + N:** Create new Voucher

**CTRL + S:** Save voucher (voucher screens then open a new voucher)

**Enter:** Move to the next field while entering data (same as Tab)

**CTRL + D:** Delete Voucher

**CTRL + Q:** Close form

**CTRL + SHIFT + C:** Copy voucher to new one

**ALT + D:** Copy row on data grid

**ALT + N:** Next Voucher

**ALT + P:** Previous Voucher

**ALT + U:** Unrelease

**CTRL + ->:** Next screen (tab)

**CTRL + <-:** Previous screen (tab)

**CTRL + H:** Back to Main Menu

**CTRL + K:** Put the cursor in the screen search box of the left-hand menu

**Common actions**

* **Copy and total on grids:** right-click a grid to **Copy cell**, **Copy row**, **Copy column** or **Copy all** (paste straight into Excel). Select 2 or more number cells to see their sum.
* **Change period on reports:** on a report result screen, click **Change period...** at the top left to change the period, dates or filters without closing the report. The print preview has the same button.
* **Reload lists:** brings newly created customer, vendor and item codes (also from other computers) into the lookup boxes of the open screen.
* **Update SmartBooks:** checks for and installs a new version.

**Left-hand menu**

The module menu stays fixed on the left of the window and does not cover the work area.

![](.gitbook/assets/general-menu-01.png)

* **Search screens:** type part of a screen name in the search box (or press **Ctrl+K**), **with or without Vietnamese accents**. The results show the module and group that contain each screen. Select a line (or press **Enter**) to open the screen.

![](.gitbook/assets/general-menu-02.png)

* **Favorites:** hover over a screen in the menu tree and click the star to **Add to Favorites**; click again to remove it. The **Favorites** tab at the top of the menu lists your frequently used screens.
* **Recent:** the **Recent** tab remembers the screens you opened lately; you can **Remove from Recent**.
* **Collapse / expand:** the **☰** button at the top of the menu collapses the menu into a strip of module icons. Click an icon and the list of functions of that module flies out; choose the screen to open and it closes again. Click **☰** again to expand. The display mode is remembered for next time.

![](.gitbook/assets/general-menu-03.png)

![](.gitbook/assets/general-menu-04.png)

> Favorites and Recent are saved separately for each user and each company on the computer you use.

**Choose columns on grids**

Every entry, report and list grid has a **Choose columns** icon at the top-left corner (above the row indicator column). Click it to hide or show columns as needed without reopening the screen.

![](.gitbook/assets/general-column-chooser-01.png)

1. Click the **Choose columns** icon at the top-left of the grid. The **Choose columns (visible / total)** box opens.
2. Tick or untick each column. The **Search columns** box helps when there are many columns. A column with a lock icon is required and always visible.
3. Some entry screens group columns (for example **Party**, **Description**, **Invoice, tax**, **Analysis codes**): tick a group to show the whole group.
4. Click **OK** to apply. Click **Reset to default** to return the grid to its original layout.

* The column layout is saved separately for each user and each screen, and is kept the next time you open it.
* On report screens, the box only lets you hide again the columns that the report is currently showing.
* On entry vouchers (cash, payable, receivable, inventory, assets...) this box replaces the former check boxes for showing/hiding columns and the button that restored the layout.

**Checks when saving a voucher**

When you click **Save** (or press **Ctrl+S**), entry vouchers validate the data and report errors in a message box:

* Completely blank lines are skipped; a line that has an amount but is missing a code (account, item code...) is **no longer deleted silently** and is reported as missing required information.
* A line that has an account but an amount of 0 is blocked (except lines that carry tax only). Inventory vouchers: the quantity must be greater than 0 for production receipts, other receipts, items released for production, other issues and transfers; on purchase receipts, return to vendor, sales and sales returns a negative quantity is not allowed, and a quantity of 0 is accepted only if the line has an amount or tax.
* An exchange rate of 0 is blocked; a line with a tax amount but no **Tax code** is blocked.
* Stock transfer: the **destination site** must differ from the **source site**.
* General Journal (GL, offset): total debit and total credit in VND must be equal; each line has either a debit or a credit, not both.
* Inventory adjustment: if the offset account is the same as the inventory account, SmartBooks asks whether to save anyway, because the ledger will not change.

**icons**

![](<.gitbook/assets/general-hotkeys-02.png>) : Back to Main Menu

![](<.gitbook/assets/general-hotkeys-03.png>): Login, Logout, Backup and restore the database

![](<.gitbook/assets/general-hotkeys-05.png>): Security

* Users
* Groups User
* Access right
* Company Information
* Access Right Module
* Delete batch list
* Form and Report system

![](<.gitbook/assets/general-hotkeys-08.png>): Input data from Excel file

![](<.gitbook/assets/general-hotkeys-09.png>) :

* Unreleased
* Delete Voucher by list

![](<.gitbook/assets/general-hotkeys-12.png>): Setup format number types for each module and forms

![](<.gitbook/assets/general-hotkeys-13.png>): Close all form – exclude Main Menu

**Language is used on Smartbooks System:**

**Language Default**

* **VN:** Vietnamese
* **EN:** English
* **KR:** Korean

Change language :

![](<.gitbook/assets/general-hotkeys-16.png>)

Other Language

* CN: Chinese
* JP: Japanese
* KH: Cambodian
