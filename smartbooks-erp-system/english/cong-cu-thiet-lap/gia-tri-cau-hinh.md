# Configuration Values

**When to use:** Set the document numbering rules, display labels, date format, and number rounding rules for each screen/document type. These configurations are shared across many operational screens when creating documents.

> _Screenshot: to be provided._

The screen consists of a list of configuration rows (each row corresponds to a screen/document type) and a detail edit dialog.

To edit configuration values:

1. Go to **Menu → Setup Tools → Configuration Values**.
2. Find the configuration row by **Form Name** and **Form Type** to edit.
3. Click **Edit** to open the detail dialog.
4. Adjust the parameters (label, number rule, date format, rounding decimals...).
5. Click **Save**.

### Main configuration value groups

- **Label and reference number:**
  - The display label on the slip and the document number generation rule.
  - The display position of the label/number/date on the document.
- **Date format:** The date display style applied to that screen/document.
- **Rounding rules:** The number of decimal places specific to currency, amount, percentage, quantity, unit price, and issue quantity, together with the corresponding rounding mode.

### Function buttons (web)

- **Edit:** Open the dialog to edit a configuration row. Requires update permission.
- **Save:** Records the configuration. If the configuration row (by Form Name + Form Type) does not yet exist, the system adds it; if it exists, it is updated.
- **Delete:** Delete a configuration row. Requires delete permission.

> **Note:** Configuration is set separately for **each screen/document type**. Changing a rounding or numbering rule only affects documents created after saving; check thoroughly because it affects all documents of that screen. Only users with update/delete permission can perform these actions.
