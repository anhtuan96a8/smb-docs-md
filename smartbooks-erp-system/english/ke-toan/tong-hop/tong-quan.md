# General Ledger — GL

General Ledger is the core of the Accounting module, where all journal entries from the sub-modules (purchasing, sales, inventory, cash, fixed assets...) and manual journal entries are gathered, forming the basis for books and financial statements. This is the point where the accounting data flow of the entire system is consolidated.

### Sub-module structure

Each screen is a separate page, grouped by function:

- **Master Data:** Chart of Accounts, Account Class, Balance Sheet Setup, Closing Entry Declaration.
- **Input:** Journal Transactions, Journal Transactions List.
- **Process:** Un-release Batches, Period Closing by Month.
- **Inquiry:** Journal Entry Detail.
- **Report:** Trial balance, Balance sheet, Income statement, Cash flow, General ledger, Product cost, COGS... (see the Reports page).

### Voucher status

- **Not posted (Hold):** a newly saved voucher, which can be edited/deleted.
- **Posted (Released/Posted):** already on the books, cannot be edited directly — it must be unreleased (Un-release) before adjustment.

### General principles

- Every journal entry must **balance**: total Debit = total Credit (both in original currency and converted amount).
- The voucher date must fall in an **open accounting period**; a closed period cannot be entered or edited.
- Record entries using the declared chart of accounts (per TT200/TT133 depending on the company's policy).

### Common shortcuts

- **F3:** open the selection list (account, customer/vendor, allocation code...).
- Standard action buttons: **New**, **Save**, **Copy**, **Delete**, **Print**, **Close**.
