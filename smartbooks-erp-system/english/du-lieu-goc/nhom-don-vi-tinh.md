# Unit Group

**When to use:** Declare a unit group together with the conversion factors between the units in the group, to support quantity conversion between purchasing, sales, and inventory units (for example: 1 carton = 24 cans). Each group consists of a group code and multiple unit rows with conversion ratios.

> _Screenshot: to be provided._

### Add a group and its unit rows

1. Go to **Menu → Master data → Unit group**.
2. Click **New**, then enter the **Group code** and a description (Vietnamese / English / Korean).
3. Click **Add row** to add a unit to the group: select the **Unit** and enter the **conversion factor** (the quantity of the base unit corresponding to the quantity of the converted unit).
4. Repeat step 3 for each unit to be added to the group.
5. Click **Save** to record the entire group and its rows.

### Edit and delete

1. Select a row on the grid to load the group and its units into the form (the group code is locked).
2. Adjust the factors or add/remove unit rows, then **Save**.
3. To **delete a single unit row**: click **Delete row** on that row.
4. To **delete the whole group**: select the group and click **Delete**.

### Main fields

- **Group code:** the unit group identifier key, required, locked when editing.
- **Description (VN / EN / KR):** the descriptive name of the group.
- **Unit:** a member unit of the group, required; a group contains several different units.
- **Conversion factor:** the pair of base-unit quantity and converted quantity, defining how many of one unit equal the other.

### Function buttons

- **New:** create a new unit group.
- **Add row:** add a unit to the group being created.
- **Save:** record the group and all conversion rows.
- **Delete row:** remove a unit from the group.
- **Delete:** delete the whole unit group.

> **Note:** An incorrect conversion factor will cause discrepancies in quantity and value on vouchers — check it carefully before saving. Unit groups are used when declaring a material to select the base unit and converted units. A group in use by a material cannot be deleted.
