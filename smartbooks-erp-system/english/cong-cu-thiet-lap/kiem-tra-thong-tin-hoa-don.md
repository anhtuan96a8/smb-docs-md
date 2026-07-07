# Check Invoice Information

**When to use:** Configure the parameters for calculating **safety stock** to support safety stock/pre-order reports, comprising three groups: period weights, ABC classification policy, and stock warning thresholds. (This is the safety stock configuration screen; the menu label "check invoice information" is a legacy name.)

> _Screenshot: to be provided._

The screen is divided into tabs/areas corresponding to the three configuration groups.

To configure:

1. Go to **Menu → Setup Tools → Check Invoice Information**.
2. Set up the three groups in turn: **Period weights**, **ABC policy**, **Stock warning thresholds**.
3. Click **Save configuration**.

### Period weights group (Weight Config)

- Each row consists of a **Time Bucket** and a **Weight level (Min Level)**.
- The weight must be greater than 0 and **the sum of all weights must equal 100**.
- Use the **Add** button to add a row and the edit/delete icons to adjust; deletion is not allowed if only one row remains.

### ABC policy group (ABC Policy)

- Each row consists of an **ABC Group** and a **Safety Month Count**.
- The number of safety months must be greater than 0.
- Used to set different safety stock levels according to the importance of the item (A/B/C).

### Stock warning thresholds group (Stock Thresholds)

- Each row consists of a **from – to gap range (Min Gap – Max Gap)**, an **Evaluate** value, and an **Alert Color**.
- The "from" value must be smaller than the "to" value and the ranges **must not overlap**.
- The alert color provides a visual display of stock levels on reports.

### Function buttons (web)

- **Add / Edit / Delete (per group):** Manage the configuration rows within each group.
- **Save configuration:** Validates all three groups and then records them. If the total weight is not 100, a threshold range overlaps, or a required value is missing, the system reports an error and does not save.

> **Note:** On Save, the system replaces the entire previous configuration of all three groups with the current data. Key constraints: the total period weight must be exactly 100, the safety month count and weight level must be greater than 0, and the threshold ranges must not overlap. This configuration directly affects the safety stock calculation and reorder warning results, so review it thoroughly before saving.
