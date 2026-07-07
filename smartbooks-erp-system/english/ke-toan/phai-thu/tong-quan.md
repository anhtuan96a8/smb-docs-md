# Accounts Receivable (AR)

Accounts Receivable manages customer receivables: recording sales invoices (revenue and receivables), tracking the balance of account 131, and producing receivable ledgers, aging reports, and output VAT statements. AR data links to the Sales module (posted output invoices are transferred to AR) and to Cash/Bank when receipts are collected.

### Sub-module structure

- **Data entry:** Enter AR voucher (sales invoice).
- **Reports:** Detail Customer Trial Balance, Balance Account 131–138, Statement of VAT Output, Output VAT Invoice, Overdue, Aging... (see the Reports page).

### Cross-module link

- Sales invoices from the **Sales module** (post output invoices) are transferred to AR for tracking receivables and revenue.
- Customer **receipts** are recorded in the Cash/Bank module (Cash Management), reducing the balance of 131.
- When an AR voucher is **posted**, the system transfers the revenue/tax journal entries to General Ledger (GL) accounting and feeds the financial statements.

### Voucher status

**Unreleased** (editable/deletable) and **Released** (must be unreleased before editing). The voucher date must fall within an open period.

> **Note:** The content references the SmartBooks (Windows) guide because it covers the same receivable business process; buttons and actions are described according to the web interface.
