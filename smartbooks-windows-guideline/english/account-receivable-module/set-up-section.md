# 3.1 Setup Section

### Customer Maintenance

**When to use:** To register and manage information for entities (customers, vendors) transacting with the company. This is a core master data used for detailed receivable/payable tracking (Receivable account 131, Payable account 331), invoice issuance management, and automatic data linking during journal entry posting.

> **Example:** Register customer "XYZ Trading JSC" — Tax code 0301234567, default receivable account 131, output VAT rate 10%, currency VND.

![](../.gitbook/assets/ar-general-01.png)

To register customer / vendor information, the user proceeds as follows:

- **Basic Information:**
  - Code / Entity Name (Customer/Vendor): Enter the identification code and full name per business registration certificate.
  - Is Vendor / Is Customer: Check the entity role; both can be selected simultaneously if the entity is both a buyer and a seller.
  - Tax Code / Address / Phone / Email: Enter contact information and tax code for VAT declaration cross-checking.

- **Default Information:**
  - Payment Terms: Select payment terms (00 - Cash, 01 - 30 days...) to automatically calculate due dates.
  - Tax Rate: Select the default VAT rate — the system will automatically assign this tax code to the entity during posting.
  - Receivable / Payable / Revenue Account: Assign default receivable/payable and revenue accounts for the entity.
  - Currency / Exchange Rate: Select the transaction currency (default VND).

- **Function Buttons:**
  - Export Excel / Import Data: Export data to Excel file or import data from external file.
  - Save / Copy / Add New / Delete / Close: Standard operations.

> **Note:** The Customer/Vendor master data is shared between the Account Receivable (AR) and Account Payable (AP) modules. When both "Is Customer" and "Is Vendor" are checked, the entity will appear in both modules.

- **Look up (get name and address by tax code):**

  The **Look up** button next to the **Registration No.** box gets the registered name and address from the tax authority's data, so you do not have to type them. The computer needs an internet connection.

  1. Press **New** and enter the **Customer ID**.
  2. On the **1. Customer Info** tab, enter the **Registration No.** (10 digits, 10 digits-3 digits for a branch, or 12 digits for an individual).
  3. Press **Look up**. The software fills in **Customer Name** and **Address**.
  4. Check the result, add the other information, then press **Save**. Look up does not save by itself.

![](../.gitbook/assets/ar-setup-taxlookup-01.png)

  - If the name or address box already has different content, the software asks before replacing it.
  - If the business is no longer active (closed, suspended, not at its registered address…), the software shows its status so you can check before trading.
  - The lookup data is collected from the tax authority's website and may be a few weeks behind the latest changes.
  - The free lookup service allows about 100 lookups every 15 minutes per internet connection. Computers in the same office or on the same server share this limit.

| Message | What to do |
|---|---|
| Please enter the tax code first. | Enter the tax code, then press **Look up** again |
| Invalid tax code. A tax code has 10 digits, 10 digits-3 digits (branch) or 12 digits (individual). | Correct the tax code format |
| Tax code … was not found at the tax authority. | Check the code against the invoice / business license; a newly registered business may not have data yet |
| Cannot connect to the tax code lookup service. Please check the internet connection of this computer. | Check the internet connection, or type the name and address by hand |
| The tax code lookup service is not responding. Please try again later. | Try again in a few minutes |
| Too many tax code lookups in a short time (the free service limits lookups). Please try again in … minute(s). | Wait the number of minutes shown on screen, then look up again |
| The tax authority records this taxpayer as: … | The partner is no longer operating normally; check before issuing / receiving invoices |

![](../.gitbook/assets/ar-setup-taxlookup-02.png)

- **Buyer's bank account on the e-invoice (Viettel V-Invoice):**

  The **3. Bank on invoice** tab of the customer list has the **Bank Account No.** and **Bank Name** boxes. The e-invoice prints the buyer's bank information only when the customer has the **Show bank account on e-invoice** box ticked (not ticked by default). For a customer that is not ticked, the invoice has no buyer bank section even if the account number has been entered.
