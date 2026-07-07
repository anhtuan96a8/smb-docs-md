# Declare E-Invoice Service Provider (Khai báo nhà cung cấp HĐĐT)

**When to use:** Declare the e-invoice service (issuance) provider that the enterprise uses — the first step to connect SmartBooks with the e-invoice issuance system. Only after the provider is set can you declare the connection account, the user account, and the e-invoice issuance template.

<figure><img src="../../.gitbook/assets/hddt-khai-bao-nha-cung-cap-hddt.png" alt=""><figcaption></figcaption></figure>

To declare the e-invoice service provider:

1. Go to **Menu → Accounting → E-Invoice → Declare E-Invoice Service Provider**.
2. Click **New**.
3. Enter the **Name** and **Code** of the e-invoice service provider.
4. Enter the **Portal Service Link** — the URL that connects to the provider's system.
5. Click **Save**.

### Main fields

- **Provider code:** The identifier of the issuance provider, required, no duplicates.
- **Provider name:** The name of the e-invoice service provider (Viettel, VNPT...), required.
- **Portal Service Link:** The connection URL to the provider's system, which must be taken exactly as provided by the provider. Required.

### Function buttons

- **F3 (at the provider code):** Look up a declared issuance provider.
- **New:** Create a new provider.
- **Save:** Record/update the provider information; the system checks that the code, name, and connection URL are not left blank.
- **Delete:** Delete a provider that has not been used.

> **Note:** The connection URL must be taken exactly from the e-invoice service provider. Do not delete a provider that is linked to an active connection account or issuance template, as it will interrupt invoice issuance.

> **As used by this organization:** The service provider is **Viettel (S-Invoice)**. Declare Viettel as the e-invoice provider, together with the connection URL issued by Viettel, as the basis for declaring the connection account and issuance template in the following steps.
