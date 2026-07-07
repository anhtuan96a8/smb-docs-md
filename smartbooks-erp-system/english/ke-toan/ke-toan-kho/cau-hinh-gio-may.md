# Machine Hour Config

**When to use:** Declare the machine running hours by operation in the period, to serve as the allocation basis for distributing machine-related manufacturing overhead (machine depreciation, electricity, machine costs — group 627...) into product cost during costing. This screen provides the machine hour input data for costing by operation.

<figure><img src="../../.gitbook/assets/ia-cau-hinh-gio-may.png" alt=""><figcaption></figcaption></figure>

To configure machine hours:

1. Go to **Menu → Accounting → Inventory Accounting → Machine Hour Config**.
2. Select the **Period** (working month) in the month selector; the system automatically takes the first and last day of the month as the period range.
3. Click **Load** to load the saved machine hour data for the period, or **Load new** to reload the list of active operations (hours initialized to 0).
4. Enter the **Machine hours** for each operation on the grid; or use **Copy from working hours** to quickly get the operation data from the Working Hour Config; or use **Allocate machine hours** to split a total number of hours by a criterion.
5. Click **Save** to record the period's machine hour data.

### Columns

- **Operation code:** The production operation code (press **F3** to look up). It is the key of each row in the period.
- **Operation name:** The operation name, displayed automatically by the code.
- **Machine hours:** The number of machine running hours of the operation in the period — the main entry field, used as the machine cost allocation basis.
- **Source operation group:** The group/list of source operations used when allocating hours.
- **Hour allocation method:** How hours are split when allocating (by standard output, by completed output...).
- **Total hours:** The total number of machine hours to allocate for the selected operation group.

### Function buttons

- **Load:** Load the saved machine hour data for the selected period.
- **Load new:** Reload the list of active operations, hours initialized to 0.
- **Recalculate:** Recalculate the machine hours based on current output data when the source figures change.
- **Copy from working hours:** Quickly sync/copy the operation list and hour structure from the Working Hour Config to the machine hour screen so you do not have to re-enter from scratch.
- **Allocate machine hours:** Open the dialog to select the source operation group, allocation method, and total hours, then automatically split them across the operations.
- **Save:** Record the period's machine hours.
- **Delete:** Delete the selected rows on the grid.
- **Export data (Excel):** Export the machine hour data to an Excel file.
- **Import file:** Load machine hour data from an Excel file per the template (download the template before importing).

> **Note:** Machine hours are usually **entered manually** or allocated by period (consolidated from machine operation logs/actual output). If an operation lacks machine hours, its machine cost allocation ratio into product cost may be 0. Distinguish it from **Working Hour Config**: working hours are the basis for labor cost, machine hours are the basis for machine-related costs.

> **Link:** Machine hours are the cost allocation basis when running **Inventory valuation / costing by operation**. When editing machine hours after costing has already been run, you must re-run the costing step so the figures are updated accordingly.
