# Form Default Rule

**When to use:** Set rules that automatically fill default values for fields on data-entry forms when certain conditions are met, reducing repetitive actions and limiting entry errors when creating documents.

> _Screenshot: to be provided._

The screen allows you to view, add, edit, and disable default rules.

To set up a default rule:

1. Go to **Menu → Setup Tools → Form Default Rule**.
2. Click **New** to create a rule, or select an existing rule to **Edit**.
3. Select the **applicable form** and the **event** that triggers the rule (for example when the user selects/enters a condition field).
4. Declare the **applicable condition** (which field equals which value) and the **default value** to assign to each field.
5. Set the **priority order** and **override mode**, then click **Save**.

### Main components

- **Applicable form:** The operational screen on which the rule takes effect; only fields in that form's allowed list can be assigned defaults.
- **Trigger event:** The moment the rule runs, for example when a field on the slip changes.
- **Applicable condition:** The set of conditions (combined with AND) that determines whether the rule is applied.
- **Default value:** The list of fields and values to assign, together with the override mode.
- **Priority order:** When multiple rules are satisfied, the higher-priority rule is applied first.
- **Override mode:**
  - **Only when empty:** Assigns only when the field is empty.
  - **Always override:** Always assigns the default value.

### Function buttons (web)

- **New / Edit:** Create or edit a rule.
- **Disable:** Stop applying a rule without deleting it.
- **Save:** Records the rule. The system validates it and only accepts fields within the form's allowed list.

> **Note:** Default rules only assist with quick filling; they do not replace business validation. The system does not auto-fill defaults when a slip has been approved/released or already has a document number. With the "Only when empty" mode, the value is assigned only when the field is still empty, avoiding overwriting data the user has already entered. Only authorized users can add/edit/disable rules.
