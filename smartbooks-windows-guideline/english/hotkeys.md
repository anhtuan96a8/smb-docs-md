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

**ALT + ->:** Next screen (tab)

**ALT + <-:** Previous screen (tab)

**CTRL + K:** Put the cursor in the screen search box of the left-hand menu

**Common actions**

* **Copy and total on grids:** right-click a grid to **Copy cell**, **Copy row**, **Copy column** or **Copy all** (paste straight into Excel). Select 2 or more number cells to see their sum.
* **Change period on reports:** on a report result screen, click **Change period...** at the top left to change the period, dates or filters without closing the report. The print preview has the same button.
* **Reload lists:** brings newly created customer, vendor and item codes (also from other computers) into the lookup boxes of the open screen.
* **Update SmartBooks:** checks for and installs a new version.

**Left-hand menu**

The module menu is on the left of the window. While you work in a screen, clicking or typing in the work area collapses it to the icon strip. When you open it again it sits on top of the work area, and it collapses once you pick a screen.

![](.gitbook/assets/general-menu-01.png)

* **Search screens:** type part of a screen name in the search box (or press **Ctrl+K**), **with or without Vietnamese accents**. The results show the module and group that contain each screen. Select a line (or press **Enter**) to open the screen.

![](.gitbook/assets/general-menu-02.png)

* **Favorites:** hover over a screen in the menu tree and click the star to **Add to Favorites**; click again to remove it. The **Favorites** tab at the top of the menu lists your frequently used screens.
* **Recent:** the **Recent** tab remembers the screens you opened lately; you can **Remove from Recent**.
* Right-click a screen in the menu to **Add to Favorites**, **Remove from Favorites** or **Remove from Recent**; the screen is not opened. The star at the end of a row (fly-out panel, Favorites and Recent lists) also adds or removes a favorite.
* **Collapse / expand:** the **☰** button at the top of the menu collapses the menu into a strip of module icons. Click an icon and the list of functions of that module flies out; choose the screen to open and it closes again. Click **☰** again to expand. The display mode is remembered for next time.

![](.gitbook/assets/general-menu-03.png)

![](.gitbook/assets/general-menu-04.png)

> Favorites and Recent are saved separately for each user and each company on the computer you use.

**Start page**

When no screen is open, the work area shows the start page: the company name, the fiscal year and two lists, **Favorites** and **Recent**. Click a line to open the screen. Right-click a line to remove it from Favorites or from Recent. The page hides when you open the first screen and comes back when you close all tabs.

![](.gitbook/assets/general-tabs-01.png)

**Working with several tabs**

Every screen opens as a tab. A voucher opened from a grid, or by double-clicking a voucher number in a report or inquiry, also gets its own tab. The tab name is the screen name plus the voucher number being shown, so you can tell at a glance which voucher each tab holds.

![](.gitbook/assets/general-tabs-02.png)

Opening several vouchers at once:

* A voucher that is already in a tab is not opened twice; SmartBooks switches to that tab.
* A blank voucher tab (a new voucher with nothing entered) is reused before a new tab is opened.
* Up to 10 voucher tabs. Beyond 10, the new voucher is loaded into the tab of the same type you are looking at; if that tab holds unsaved entries, SmartBooks asks first.

Right-click menu on a tab. Right-click a tab name to open it.

![](.gitbook/assets/general-tabs-03.png)

* **Close**, **Close All But This**.
* **Float**: the tab becomes an independent window that you can place beside the main window. To bring it back, right-click it and choose **Dock**.
* **New Vertical Tab Group** or **New Horizontal Tab Group**: view two tabs at the same time (see below).
* **Open Another Copy**: see below.
* Once the tabs are split into groups you also get **Move to Next Tab Group**, **Move to Previous Tab Group** and **Merge Tab Groups**.

Viewing two screens side by side. Choose **New Vertical Tab Group** and the current tab moves to a new group on the right (or below, with the horizontal option). Each group has its own tab strip and both screens stay visible. Use it to compare a voucher with a report, or two vouchers, without switching back and forth. Choose **Merge Tab Groups** to return to a single row of tabs.

![](.gitbook/assets/general-tabs-04.png)

Open Another Copy. To see the same screen twice, for example a report for two different periods, right-click the tab and choose **Open Another Copy**, or hold **Ctrl** while clicking the menu item of a screen that is already open. It works for reports, inquiries, lists and voucher screens (the extra copy is a blank voucher). Master-data screens cannot be opened twice.

**Voucher list**

Clicking one of the frequently used voucher entry screens in the menu now opens a **voucher list** first instead of a blank voucher. This applies to: vendor invoices, sales invoices, cash receipts, cash payments, bank receipts, bank payments, general journal entries, other journal entries, fixed asset disposal and cost adjustment, and inventory receipts, issues, adjustments and transfers.

![](.gitbook/assets/voucher-list-01.png)

- **Filter:** choose the **Period** (This month, Last month, This quarter, This year, or Custom to enter From date and To date) and the **Status** (All, Not released, Released), then click **Load** (F5). The filter is remembered for each screen until you exit the program.
- **Not released** vouchers show their status in red. The grid footer shows the number of vouchers and the total converted amount.
- General journal entries have an extra **Type** column that separates manual entries, exchange-rate revaluation entries and automatic exchange-rate difference entries.
- **Open a voucher:** double-click the row, press **Enter** or click **Edit**. The voucher opens in its own tab. After you save it and return to the list tab, the list reloads by itself.
- **Add a voucher:** click **Add new**, press **Ctrl+N** or **Insert**.
- **Detail lines:** the lower half shows the lines of the selected voucher (debit account, credit account, item, quantity, amount, description...) so you can check it without opening the voucher. Click **Hide details** to give the whole screen to the list and **Show details** to bring it back. This choice and the height of the lower half (drag the splitter) are remembered for each user and each list.

**Working on several vouchers at once**

Tick the box at the start of each row to select several vouchers (the box in the column header selects all). If no row is ticked, the buttons work on the current row.

- **Release:** releases the selected vouchers that are not released yet. Inventory receipts, issues and transfers are released on the inventory release screen, so their lists have no Release button.
- **Unrelease:** unreleases the selected released vouchers.
- **Delete:** deletes the selected vouchers that are not released (or press **Delete** in the grid). Released vouchers must be unreleased first.
- **Print:** opens the print preview of the selected vouchers, up to 10 at a time.
- **Duplicate:** opens the current voucher and creates an identical new, unsaved voucher for you to edit and save.

SmartBooks asks for confirmation once, showing how many vouchers will be processed and how many will be skipped.

![](.gitbook/assets/voucher-list-02.png)

Each voucher is processed exactly as if you opened it and clicked the button yourself: the checks on saving, the closed-period check and user rights all still apply. If a voucher raises its own question (for example a duplicate invoice number, or a cash purchase of 5 million or more), the program waits for your answer. At the end SmartBooks reports how many vouchers were processed and why each remaining voucher was not.

![](.gitbook/assets/voucher-list-03.png)

> A voucher that is being edited and not yet saved in another tab is skipped so that your unsaved changes are not lost.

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
* General Journal: a tax line (accounts 133, 333) may have an amount of 0 and only the amount before tax, so that it reaches the tax list.
* Filtered grid: when you save, the grid filter is cleared so that every line is checked and saved. The **Total** box at the top of the voucher is always the total of the whole voucher; the grid column footers still follow the lines currently shown.

**Voucher changed elsewhere**

With several tabs or several computers, two people may edit the same voucher. The one who saves last no longer overwrites the other: if the voucher was changed or deleted in another tab or on another computer after you opened it, clicking **Save** shows the message below and the voucher is not saved.

![](.gitbook/assets/general-save-conflict-01.png)

Reopen the voucher to see the latest version, then enter your changes again. This applies to payable, receivable, cash and bank receipts and payments, general journal, asset write-off, and inventory vouchers (receipts, issues, transfers, adjustments).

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
