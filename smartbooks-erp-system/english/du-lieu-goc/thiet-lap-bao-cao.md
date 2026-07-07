# Report setup (Setup Reports)

**When to use:** Declare and configure the catalog of shared dynamic reports. Each report is linked to a report group/module, a data source, a template file path (Excel/Crystal), and filter parameters. The shared report screens read the configuration here to display the correct columns and filter parameters, and to allow viewing on the grid, exporting to Excel, or printing.

> _Screenshot: to be provided._

To set up a report:

1. Go to **Menu → Master data → Report setup**.
2. Click **New** (or Ctrl+N), enter the **Report code** and **Report name**.
3. Select the **Report group/module**; the system automatically fills in the Excel file folder path according to the selected group.
4. Declare the **data source**, **parameters**, the name translation keys, and turn on the filter/function flags you need.
5. Click **Save** (or Ctrl+S).

### Explanation of the main fields

- **Report code:** the report identification key, required and unique. Used for saving, looking up, and deleting.
- **Report group/module:** the group containing the report; when selected, it automatically fills in the template file folder path.
- **Report name (VN):** required. The English/Korean names are currently copied from the Vietnamese name on save.
- **Data source:** the data source the report runs to retrieve figures, required.
- **Parameters:** the set of parameters passed to the data source; used as parameters when viewing the report.
- **Report name / table name translation keys:** translation keys for displaying multilingual titles, required.
- **Excel / Crystal file path:** the path to the template file for exporting or printing.
- **Display flags:** allow viewing on the grid, allow exporting to Excel, allow printing.
- **Filter flags (from date, to date, customer, supplier, warehouse, account, etc.):** determine which filter fields are displayed on the shared report screen.
- **Order:** the sort order of the report in the list.

### Function buttons

- **New (Ctrl+N):** creates a new report.
- **Save (Ctrl+S):** records the report configuration.
- **Delete (Ctrl+D):** deletes the selected report; if the report is in use, the system will block the deletion.
- **Upload file (Upload):** uploads the Excel template file to the report folder on the server. This operation only saves the template file; it does not create/edit a report configuration row.

### Note

> Select the group/module first so that the Excel file folder path is filled in automatically, avoiding entering the wrong path.

> The data source and parameter set must match the template file, otherwise the report will run incorrectly or be missing figures.

> Uploading a file only places the template file into the folder; for the report to work you must still fully declare the configuration row and save it.
