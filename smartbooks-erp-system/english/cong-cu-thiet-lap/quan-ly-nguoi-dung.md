# User Manager

**When to use:** Create and update user login accounts, assign permission groups, and enable/disable active status. This is the administrator's screen, different from the Change Password screen (for the currently logged-in user).

> _Screenshot: to be provided._

The screen consists of a user list and an account information entry area.

To create or edit a user:

1. Go to **Menu → Setup Tools → User Manager**.
2. Click **New** to create an account; or **double-click** a row in the list to edit.
3. Enter the **Login name (User ID)**, **Full name (User Name)**, **Password**, and **Re-enter password**, select the **Permission group (Group ID)**, and enter **Department / Phone / Email** if available.
4. Set the **Active status** (activate or deactivate).
5. Click **Save**.

### Main fields

- **Login name:** The login account code, normalized to uppercase; required.
- **Full name:** The user's display name; required.
- **Password / Re-enter password:** The two fields must match; the password is encrypted before saving.
- **Permission group:** The permission group assigned to the user (defaults to the common group when creating new).
- **Active status:** Active allows login; deactivated blocks login but keeps the account.

### Function buttons (web)

- **New:** Create a new account with default values. Requires create permission.
- **Save:** Records the account (add new or update). Requires update permission.

> **Note:** The password is encrypted in the browser before being sent to the server. Prefer **deactivating** accounts no longer in use rather than deleting them, to preserve the activity history. The assigned permission group determines the user's access scope; combine it with the module/form/warehouse permission screens for detailed control.
