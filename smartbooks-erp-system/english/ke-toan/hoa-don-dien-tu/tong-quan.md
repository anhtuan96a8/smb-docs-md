# E-Invoice (Hóa đơn điện tử)

The E-Invoice module connects SmartBooks with the e-invoice service provider to issue, manage, and track electronic output invoices. The process consists of: declaring the connection (service provider, account, user, invoice symbol/template number), pushing sales documents to the e-invoice system, issuing invoices, and tracking/cancelling.

### Sub-module structure

- **Declaration:** Declare E-Invoice Service Provider, Declare E-Invoice Service Account, Declare E-Invoice User Account, Register invoice symbol/template number.
- **Data entry:** E-Invoice list, Push documents to E-Invoice.
- **Processing:** Issue invoice, Track e-invoices.

### Overall process

1. Declare the **connection** to the e-invoice service provider (one time): service provider, service account, user account.
2. Register the **symbol and number range** (issuance notice) for each invoice template.
3. From the sales/receivable document, **push the document to the E-Invoice system**, then **issue the invoice** to send it to the provider.
4. **Track** issued invoices, and handle cancellation/adjustment when needed.

> **Service provider:** The organization uses the e-invoice service of **Viettel (S-Invoice / Viettel Invoice)**. The connection declaration and issuance steps below apply to the Viettel service; account/connection key information is provided by Viettel to the enterprise.

> **Note:** Screenshots to be provided.
