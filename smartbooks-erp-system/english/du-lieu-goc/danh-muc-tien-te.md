# Currency list (Currency List)

**When to use:** Declare the currencies used in transactions along with their exchange rates and effective dates. Select one currency as the main currency (usually VND, with an exchange rate of 1); other foreign currencies have their exchange rates entered and are used when creating vouchers.

> _Screenshot: to be provided._

### New

1. Go to **Menu → Master data → Currency list**.
2. Click **New** (or Ctrl+N).
3. Enter the **Currency code** (up to 3 characters, e.g. VND, USD), **Vietnamese/English name**, **Exchange rate**, and **Effective date**.
4. Click **Save** (or Ctrl+S).

### Edit

1. Select the row to be edited to load the information onto the form (the currency code is locked and cannot be changed).
2. Adjust the exchange rate, description, or effective date, click **Save**.

### Delete

1. Select the row to be deleted, click **Delete** (or Ctrl+D), and confirm. A currency currently used by a customer or in purchase/sales vouchers cannot be deleted.

### Main fields

- **Currency code:** the currency code, up to 3 characters (required).
- **Vietnamese name / English name:** the description of the currency; at least one of the two must be entered (required).
- **Exchange rate:** the conversion rate against the main currency (required, cannot be negative). The main currency has an exchange rate of 1.
- **Effective date:** the date from which the exchange rate applies (required).
- **Main currency:** marks the system's main currency. Only one currency can be set as the main currency; if another currency is already the main currency, the system will report an error.

### Function buttons

- **New / Save / Delete:** add, save, and delete currencies.
- **Export Excel:** export the currently displayed currency list to an Excel file.

> **Note:** For foreign currency transactions, the actual exchange rate is re-entered on each voucher according to the date it is generated; the rate in the list serves as the default reference value.
