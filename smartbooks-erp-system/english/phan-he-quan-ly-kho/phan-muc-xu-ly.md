# Processing Section — Inventory Management Module

This section covers the approval, confirmation, and posting steps that officially update transactions into inventory and cost of goods.

---

### Posting / Period Closing (Post Transactions — Closing Period)

**Scope:** Post the inventory vouchers within the period to officially update inventory and provide the basis for cost-of-goods calculation; close the period to finalize the figures.

Go to **Menu → Inventory Management → Posting / Period Closing**. Choose the **Period** to post, review the voucher list, then perform the posting. Once the period is closed, vouchers within the period can no longer be edited.

> **Note:** Only post after you have finished reviewing the vouchers in the period; closing the period affects all inventory and cost-of-goods reports.

---

### Inventory Request Approval (IR Approval)

**Scope:** Approve pending request (IR) vouchers. Go to **Menu → Inventory Management → Request Approval**, filter and select a voucher, and click **Approve** or **Reject**. Only an approved IR can generate a stock transfer voucher.

---

### Stock Check Approval

**Scope:** Approve stock check vouchers. After approval, the system automatically generates an adjustment voucher (AJ) for the difference. Go to **Menu → Inventory Management → Stock Check Approval**, filter, select a voucher, and click **Approve** or **Reject**.

---

### Stock Transfer Confirm

**Scope:** The destination warehouse confirms receipt of goods to complete the stock increase at the receiving warehouse for stock transfer vouchers.

Go to **Menu → Inventory Management → Stock Transfer Confirm**. Set the filter conditions, select the voucher to confirm, check the actual received quantity, then **Confirm**.

> **Note:** Before confirmation, stock at the destination warehouse has not increased. This is a mandatory step to complete the stock transfer flow.

---

### All Transactions Report (All of Transactions Inventory)

**Scope:** Consolidates all input/output/transfer transactions in the period for checking and reconciliation. There are two versions: with cost and without cost (nocost) for a quick view before costing.

Set the conditions (period, warehouse, item) and **Preview**; use **Export Excel** to export.
