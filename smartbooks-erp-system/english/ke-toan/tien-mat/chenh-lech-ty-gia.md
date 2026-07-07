# Exchange Rate Difference

**When to use:** At period end, revalue the balances of foreign-currency-denominated accounts (foreign-currency deposits, foreign-currency payables/receivables) at the closing exchange rate and generate the corresponding exchange rate difference (gain/loss) entry — instead of calculating and recording it manually.

<figure><img src="../../.gitbook/assets/ca-chenh-lech-ty-gia.png" alt=""><figcaption></figcaption></figure>

To revalue the exchange rate difference:

1. Go to **Menu → Accounting → Cash → Exchange rate difference**.
2. Select the **Period** to revalue and the applicable **closing exchange rate**.
3. Click **View/Compute** for the system to compute the difference between the recorded rate and the closing rate on the foreign-currency balances.
4. Check the result then **Save/Create entry** to generate the exchange rate difference entry.

- **Main fields:** Revaluation period, Closing exchange rate, the foreign-currency account/partner being revalued.

### Revaluation cases

The system has dedicated revaluation screens for each foreign-currency-denominated object:

- **Foreign-currency cash balances** (cash on hand/deposits — accounts beginning with 1/2).
- **Closing balances** of foreign-currency accounts.
- **Foreign-currency payables/receivables** — receivables 131/138, payables 331/338, advances 141/244/341 (tracked by customer/supplier/employee partner).

### Accounting entries

- Account **413 — Exchange rate difference** is the intermediary account that records the difference upon revaluation.
- Period-end closing: the FX **gain** portion is closed **413 → 515**; the **loss** portion is closed **413 → 635**.

> **Note:** The exchange rate difference entry is transferred to general-ledger (GL) accounting and affects the business result. Only perform it after all foreign-currency movements of the period have been posted.
