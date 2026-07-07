# Period Closing by Month (Closing Data By Month)

**When to use:** Close the accounting period by month to lock the figures, blocking entry/editing/posting of vouchers within the closed period. Perform this after checking and posting all vouchers of the period.

<figure><img src="../../.gitbook/assets/gl-khoa-ky-theo-thang.png" alt=""><figcaption></figcaption></figure>

To close a period:

1. Go to **Menu → Accounting → Period Closing by Month**.
2. Enter the **Accounting period** to close in month-year format (for example `01-2026`).
3. Click **Save** to add the closing command. The system scans for unposted vouchers before allowing the close.
4. To reopen a closed period: select that period row and click **Delete** (remove the closing command).

- **Function buttons (web UI):**
  - **Save:** record the closed period.
  - **Delete:** reopen a closed period/year when adjustment is needed (delete right required).
  - **Close:** exit the screen.

> **System validations on close:** Before closing, the system checks for unposted vouchers in the related modules (Payables, Receivables, Cash, Inventory). If unposted vouchers remain, the system indicates they must all be posted before closing the period. When the period is closed, the general ledger journal entries of the period are simultaneously moved to Posted status.

> **Note:** A closed period blocks all entry/editing/posting operations within that period. To adjust a voucher in a closed period, you must reopen the period first.
