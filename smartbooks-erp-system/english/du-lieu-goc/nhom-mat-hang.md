# Item Group

**When to use:** Declare item groups to group materials/finished goods for management and report aggregation. An item group is a simple lookup list, used as an additional classification criterion when declaring items and when filtering and aggregating data by group.

> _Screenshot: to be provided._

### Steps

1. Go to **Menu → Master data → Item group**.
2. Click **New** and enter the **Group code**.
3. Enter the group name (Vietnamese, English, Korean if needed) and notes.
4. Click **Save**.
5. To **edit**: select a row in the list (or re-enter an existing code and leave the field), adjust the name/notes, and **Save**. The group code is locked when editing.
6. To **delete**: select the group and click **Delete**. The system blocks deletion if the group is currently used by an item.

### Main fields

- **Group code:** primary key, required, automatically capitalized, cannot be edited after saving.
- **Group name (Vietnamese):** optional, the display name of the group.
- **Group name (English):** optional.
- **Group name (Korean):** optional.
- **Notes:** optional, additional description of the group.

### Function buttons

- **New:** reset the form to enter a new group.
- **Save:** add or update the group.
- **Delete:** delete the selected group (only when it is not used by any item).
- **Export Excel:** export the group list to an Excel file.

> **Note:** Only the group code is required; the names and notes are optional. The item group is assigned to items in the Item list and is used as a filtering/aggregation criterion in inventory and purchase/sales reports by group.
