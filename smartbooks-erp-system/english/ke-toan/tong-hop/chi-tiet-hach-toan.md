# Journal Entry Detail (All Journal Entry Detail — Inquiry)

**When to use:** Query all recorded entries (Debit/Credit journal entries) from every module within a time range to check, reconcile figures, and trace back to the source voucher before producing reports or closing the books. This is a view-only screen.

<figure><img src="../../.gitbook/assets/gl-chi-tiet-hach-toan.png" alt=""><figcaption></figcaption></figure>

### Query steps

1. Go to **Menu → Accounting → Journal Entry Detail**.
2. Enter **From date / To date** (defaults to the beginning – end of the current month). Condition: From date ≤ To date.
3. Click **Preview** to load the list of entries into the grid.
4. **Double-click** a row to open the **source voucher** in the module where it originated (GL journal entry, AP/AR purchase/sales invoice, CA receipt/payment voucher, inventory voucher...). For posted vouchers, the action may require unreleasing before entering to edit.
5. Click **Export Excel** to export (supports **multiple sheets**) for reconciliation.

### Column explanations

- Date, Voucher number, Source module (Module), Voucher type (TranType).
- Debit account / Credit account, Amount (original currency / converted), Description.
- Object (customer/vendor), invoice information if any.

### Function buttons (web UI)

**Preview**, **Export Excel** (multiple sheets), double-click to open the source voucher.

> **Note:**
> - The data reflects the figures **after posting**. Not-posted vouchers do not yet appear fully.
> - From this screen you can trace back to the source voucher in many different modules — convenient when reviewing discrepancies or checking the entries of a specific transaction.
