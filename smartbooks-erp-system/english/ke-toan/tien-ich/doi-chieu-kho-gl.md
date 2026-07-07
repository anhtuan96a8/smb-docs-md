# Check Inventory To GL

**When to use:** Reconcile inventory vouchers with the general ledger (GL) — check whether an inventory slip is eligible to be posted to the GL, whether it already has a corresponding GL line, the difference between the inventory figure (Sub) and the GL, and whether any account setup is missing. This helps detect inventory vouchers that are not/incorrectly posted to the GL before reporting.

<figure><img src="../../.gitbook/assets/uf-doi-chieu-kho-gl.png" alt=""><figcaption></figcaption></figure>

To check the inventory and GL detail:

1. Go to **Menu → Accounting → Utilities → Check inventory to GL detail**.
2. Select the **From date / To date** to check.
3. Click **Check** for the system to load the list of inventory slips and compare with the GL figures.
4. Review the lines: slips not yet posted to GL, GL/Sub differences, missing account setup; trace back to the corresponding voucher to handle it.

- **Main columns:** Inventory slip number, Date, Inventory account, Value per inventory (Sub), Value per GL, Difference, status (posted to GL / not yet / missing setup).
- **Function buttons (web):** Check, open the original voucher, Export Excel.

> **Note:** Inventory – GL differences are usually due to inventory vouchers not yet posted, incomplete inventory costing, or manual posting with the wrong inventory account. Resolve all differences before closing the books.
