# Working Hour Config

**When to use:** Declare the working (labor) hours by operation in the period, to serve as the allocation basis for distributing labor cost/manufacturing overhead (group 627...) into product cost during costing. This screen provides the working hour input data for costing by operation.

<figure><img src="../../.gitbook/assets/ia-cau-hinh-gio-cong.png" alt=""><figcaption></figcaption></figure>

To configure working hours:

1. Go to **Menu → Accounting → Inventory Accounting → Working Hour Config**.
2. Select the **Period** (working month) in the month selector; the system automatically takes the first and last day of the month as the period range.
3. Click **Load** to load the saved working hour data for the period, or **Load new** to reload the list of active operations (hours initialized to 0) when the period has no data yet.
4. Enter the **Working hours** for each operation directly on the grid; or use **Allocate working hours** to split a total number of hours by a criterion.
5. Click **Save** to record the period's working hour data.

### Columns

- **Operation code:** The production operation code (press **F3** at the field to look up an operation). It is the key of each row in the period.
- **Operation name:** The operation name, displayed automatically by the code.
- **Working hours (labor hours):** The number of labor hours of the operation in the period — the main entry field, used as the allocation basis.
- **Source operation group:** The group/list of source operations used when allocating hours.
- **Hour allocation method:** How hours are split when allocating (for example by standard output, by completed output).
- **Total hours:** The total number of hours to allocate for the selected operation group.

### Function buttons

- **Load:** Load the saved working hour data for the selected period.
- **Load new:** Reload the list of active operations, hours initialized to 0 (used for a new period).
- **Recalculate:** Recalculate the hours based on current output data when the source figures change.
- **Allocate working hours:** Open the dialog to select the source operation group, allocation method, and total hours, then automatically split them across the operations on the grid.
- **Save:** Record the period's working hours.
- **Delete:** Delete the selected rows on the grid.
- **Export data (Excel):** Export the working hour data to an Excel file.
- **Import file:** Load working hour data from an Excel file per the template (click the template button to download the template first).

> **Note:** Working hours are usually **entered manually** or allocated by period (consolidated from the production department's actual timekeeping/output data). If an operation lacks working hours, its cost allocation ratio into product cost may be 0.

> **Link:** Working hours are the cost allocation basis when running **Inventory valuation / costing by operation**. When editing working hours after costing has already been run, you must re-run the costing step so the product cost figures are updated accordingly.
