# Fixed Asset (FA)

The Fixed Asset module manages the entire asset lifecycle: declaring the asset list and asset groups, recording additions, running monthly depreciation, revaluation, and disposal; it also manages the allocation of prepaid expenses / tools & supplies (account 242). Depreciation, allocation, and disposal entries are transferred to general accounting (GL).

### Sub-module structure

- **Master data:** Fixed asset group list, Fixed asset list, Allocation expense list (tools & supplies / prepaid).
- **Data entry:** Fixed asset disposal, Fixed asset revaluation.
- **Processing:** Calculate depreciation, Allocate prepaid expenses.
- **Reports:** Fixed asset list, Monthly depreciation table, Detailed/summary asset statement, Expense allocation... (see the Reports page).

### General principles

- Depreciation and allocation are calculated using the **straight-line method** based on the original cost and the declared number of depreciation/allocation months.
- Each fixed asset group is linked to a **default posting account** to automate entries when recording additions, depreciation, and disposal.
- Asset disposal: the system automatically calculates the net book value and records the disposal gain/loss.

> **Note:** The content references the SmartBooks (Windows) guide because the fixed asset business logic is the same; buttons and operations are described according to the web interface. Screenshots to be provided.
