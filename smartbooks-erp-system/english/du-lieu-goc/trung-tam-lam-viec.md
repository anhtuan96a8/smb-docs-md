# Work Center

**When to use:** Declare the catalog of centers/areas where production operations are carried out. A work center is reused when configuring operations and job centers in the production model, and is the basis for calculating capacity, time, and cost for each work area.

> _Screenshot: to be provided._

To declare a work center:

1. Go to **Menu → Master data → Work center**.
2. Click **New**, enter the **Code** and **Name** of the center.
3. Declare the capacity and cost parameters (efficiency, capacity, working time, cost, etc.) if your organization tracks them.
4. Turn on the **Active** status and click **Save**.

### Explanation of the main fields

- **Code:** the work center code, which is the identification key, required and unique. The system automatically converts it to uppercase on save.
- **Name (Vietnamese):** the center name, required. You may also enter an English name and a Korean name (optional).
- **Time efficiency and Capacity:** capacity parameters, must not be less than 0. Default 100.
- **Working time:** the standard number of working hours, must not be less than 0. Default 40.
- **Setup / cleaning time:** the setup and cleaning time before/after an operation (optional).
- **Cost by time / by labor:** cost unit prices, must not be less than 0.
- **OEE target:** the equipment effectiveness target (optional).
- **Cost account:** the accounting account linked to the center (optional).
- **Note:** additional description (optional).
- **Active:** only active centers should be used when configuring operations.

### Function buttons

- **New:** creates a new work center.
- **Edit:** opens a row to edit its information.
- **Copy:** creates a new record based on an existing center (a new code must be entered).
- **Delete / Delete multiple:** deletes one or more selected rows.
- **Save:** records the information.
- **Export:** exports the list of centers to Excel.

### Note

> It is best to declare work centers **before** configuring operations and job centers, because those screens reference the center codes defined here.

> Do not delete a center that is used by an operation or job center, to avoid breaking production data links.
