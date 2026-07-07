# Process Inventory (Inventory / Product Costing)

**When to use:** At period end, run inventory cost and product costing following the sequence of costing steps. The results update COGS for issue documents, the costed value of finished goods receipts, and post the cost entries to the general ledger (GL).

<figure><img src="../../.gitbook/assets/ia-tinh-gia-ton-kho.png" alt=""><figcaption></figcaption></figure>

### Prerequisites before costing

- All inventory receipt/issue and production documents for the period have been posted.
- **Inventory Approval** has been completed for the period's documents.
- Allocation bases (**working hours**, **machine hours**) have been configured if applicable.

### Costing method

The system computes **phase-based costing (by operation/phase)**, with two methods for costing issues/on-hand quantities:

- **Monthly weighted average (BQTGD):** computes a weighted average cost for the whole period (month).
- **Moving weighted average (AGTTLNX):** computes the average cost per document line, sequentially over time.

Production costs are allocated to products by one of the following bases: **by completed output, by direct material cost (621), by working hours, by machine hours, by standard (BOM), by standard quantity**. Costs are grouped by 621/622/627 (direct materials / labor / manufacturing overhead) for each operation.

### Sequence of steps (run in the period-processing screen)

1. Go to **Menu → Accounting → Inventory Accounting → Process Inventory**, select the **Period** to be costed. The orchestration screen (ProcessIN) runs sequentially:
   - **Post/close the period's inventory batches (Release batches)** and **clear the old prices** for the period.
   - **Apply receipt prices** — determine the receipt unit cost for purchased/received items.
   - **Compute weighted average cost** (monthly weighted average or moving weighted average per configuration) for raw materials.
   - **Compute phase-based costing:** gather 621/622/627 costs by operation → **allocate to products** by the selected basis → compute the finished-goods unit cost and the **closing WIP value (154)**.
   - **Apply finished-goods receipt prices** and **apply transfer prices**.
   - **Apply issue prices** for inventory issue documents.
   - **Apply COGS** for sold items.
2. Monitor the progress and results of each step; handle warnings (missing prices, negative stock, rounding differences) if any.
3. Once complete, the system updates COGS/costing and posts the cost entries to the general ledger.

### Function buttons (web interface)

Select the period, **Run/Process** individual steps or the whole workflow, **View results**, **Export to Excel**; the costing steps have **Save/Post** buttons to save the result and move to the next step.

> **Note:**
> - Costing is the **final step** in the inventory period-close workflow — only run it once all of the period's transactions are complete and approved.
> - **Re-running** will recompute the period's COGS; it must be performed in the correct step order.
> - After costing, reconcile inventory against the general ledger using **Utilities → Inventory–GL Reconciliation** and review the COGS/costing reports.

> **Organization-specific configuration:** The choice of costing method (monthly weighted average or moving) and the cost allocation basis are set in the system's costing configuration. If the organization has a specialized phase-based process (reverse product routes, special operations), the system supports catch-up runs — contact us to add a dedicated description if needed.
