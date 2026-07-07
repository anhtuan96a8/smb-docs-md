# Check Vouchers (Check Transaction Balance)

**When to use:** Check the vouchers posted to the general ledger (GL) that are unbalanced — the Debit amount does not equal the Credit amount, missing account, or currency mismatch. This helps detect errors before reporting/closing the books. This is a view-only screen; it does not edit directly.

<figure><img src="../../.gitbook/assets/uf-kiem-tra-chung-tu.png" alt=""><figcaption></figcaption></figure>

### Checking steps

1. Go to **Menu → Accounting → Utilities → Check transaction balance**.
2. Click **Check**. The system scans all GL vouchers and lists the problematic ones. When finished, it displays a completion message.
3. View the result list; use the filter/sort box on each column to narrow down.
4. Open the corresponding voucher in the source module to adjust it.

- **Main columns:** Voucher number, Module, Discrepancy type (Debit≠Credit / missing account / currency mismatch), Difference.
- **Function buttons (web):** **Check**, filter/sort by column, pagination.

> **Note:** This screen only detects and lists; the correction is done in the original voucher in the corresponding module. It should be run periodically and before closing the books.
