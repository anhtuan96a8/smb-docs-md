# Cash & Bank (Cash Management — CA)

The Cash & Bank module manages receipts and payments through the cash fund (account 111) and bank accounts (account 112): receipt vouchers, payment vouchers, bank debit/credit advices, period-end FX difference revaluation, and the cash/bank books. Receipts/payments link to Accounts Receivable (AR) and Accounts Payable (AP).

### Sub-module structure

- **Master data:** Department list, Position list, Employee list.
- **Data entry:** Cash payment, Bank payment, Cash receipt, Bank receipt.
- **Processing:** FX difference (revaluation of foreign-currency balances at period end).
- **Reports:** Cash Books, Bank Books, Print receipt/payment vouchers, Cash In/Out Journal Entry... (see the Reports page).

### Cross-module link

- A **payment voucher** settling a payable can be linked to an **Accounts Payable (AP)** voucher to reduce the balance of 331.
- A **receipt voucher** collecting from a customer can be linked to an **Accounts Receivable (AR)** voucher to reduce the balance of 131.
- When a receipt/payment voucher is **posted**, the system transfers the journal entry to General Ledger (GL) accounting.

### Voucher status

**Unreleased** (editable/deletable) and **Released** (must be unreleased before editing). The voucher date must fall within an open period.

> **Note:** The content references the SmartBooks (Windows) guide because it covers the same cash/bank business process; the web interface splits it into separate screens for cash and bank.
