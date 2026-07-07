# System Parameter

**When to use:** Configure system-level operating parameters as "parameter name – value" pairs that control how the software works across the entire organization.

> _Screenshot: to be provided._

The screen consists of a parameter list and a detail edit dialog.

To edit system parameters:

1. Go to **Menu → Setup Tools → System Parameter**.
2. Find the parameter to edit in the list and click **Edit** to open the dialog.
3. Enter the **Value** and accompanying information (effective period, note).
4. Confirm and click **Save**.

### Main fields

- **Parameter:** The key that identifies the parameter; required.
- **Value:** The value applied to the parameter; required.
- **Value Type:** The data type of the value.
- **From date – To date:** The period during which the parameter is effective. The system checks that "From date" is not greater than "To date".
- **Note:** Explains the purpose of the parameter.

### Function buttons (web)

- **Edit:** Open the dialog to edit a parameter. Requires update permission.
- **Save:** Updates the parameter value after confirmation. Requires update permission.

> **Note:** System parameters control the general behavior of the software (for example enabling/disabling features, thresholds, configuration codes). The specific parameter list is declared by the organization during implementation. Only edit them when you clearly understand the impact, as changes may affect many modules. Only users with update permission can perform these actions.
