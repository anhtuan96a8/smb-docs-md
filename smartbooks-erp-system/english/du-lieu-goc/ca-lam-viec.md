# Shift

**When to use:** Declare the production shifts along with their working time frames. Work shifts are selected when creating production orders and recording output, used to track productivity and progress by shift.

> _Screenshot: to be provided._

To declare a work shift:

1. Go to **Menu → Master data → Shift**.
2. Click **New**, then enter the **Shift code** and **Shift name**.
3. Select the **Start time** and **End time** of the shift. Only the hour/minute portion is meaningful; the system stores only the time frame within a day, not a specific date.
4. Mark **Active** and enter a **Note** if needed.
5. Click **Save**.

### Main fields explained

- **Shift code:** the identifier key of the shift, must be unique; the system automatically normalizes it to uppercase on save (required).
- **Shift name:** the display name of the shift; you can also enter English and Korean names (at least the main name is required).
- **Start time:** the time the shift starts within the day (required).
- **End time:** the time the shift ends within the day (required).
- **Note:** additional description of the shift (optional).
- **Active:** only active shifts appear in the selection list when creating production orders and recording output (optional).

### Function buttons

- **New:** opens the entry screen for a new shift.
- **Copy:** creates a new shift based on an existing one (the shift code is left blank for re-entry).
- **Edit:** opens the selected shift for editing the time frame and name.
- **Delete / Delete multiple rows:** deletes the selected shift or the ticked rows.
- **Save:** records the work shift.
- **Export Excel:** exports the shift list to Excel.

### Note

> If you enter an end time earlier than the start time, the system will warn you. For overnight shifts (for example, 22:00 to 06:00 the next day), reconfirm the declaration convention with your organization before use.

> The work shift is a shared list used for production orders; changing a shift code already in use may affect the documents already recorded under that shift. You should mark a shift inactive instead of deleting one that already has data.
