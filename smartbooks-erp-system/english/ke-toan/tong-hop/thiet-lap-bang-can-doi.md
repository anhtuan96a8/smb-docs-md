# Setup Balance Sheet

**When to use:** Declare the line-item structure of the Balance Sheet (and related financial statements) — mapping accounts to each line item so the system generates the report automatically.

<figure><img src="../../.gitbook/assets/gl-thiet-lap-bang-can-doi.png" alt=""><figcaption></figcaption></figure>

### Hierarchical structure

The report is built on 4 levels, with account figures rolled up progressively into line items:

1. **Declare report lines (Setup BS):** each line has a **Code**, **Name (VN/EN/KR)**, and a **Total** line flag. (On save, the system records the entire table.)
2. **Assign accounts to a line code (GL BS Description):** map each account to a report line code.
3. **Roll up to level 2 (BS Code 2):** aggregate the line codes into level-2 line items, with a **plus/minus sign (AmtType +/−)**.
4. **Roll up to level 1 (BS Code 1):** aggregate level 2 into level-1 line items, with a plus/minus sign and an **end-of-period total (EndTotal)** flag.

Thus the mapping chain is: **Account → Line code (Code) → Level-2 line item → Level-1 line item**; the **AmtType (+/−)** field determines the sign when rolling up to the parent level.

To set up:

1. Go to **Menu → Accounting → Setup Balance Sheet**.
2. Declare the **report lines** (code, name, total line).
3. Assign **accounts** to each line code, then roll them up into the level-2 and level-1 line items (set the +/− sign).
4. Click **Save**.

> **Note:** The system is usually pre-configured according to the applicable financial statement template; when adding a new account, it must be assigned to the correct line code so the report shows complete figures. The +/− sign at each level determines whether an account is added to or subtracted from the line item.
