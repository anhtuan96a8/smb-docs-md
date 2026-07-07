# Data entry section — Quality Control Module

This section explains how to create the quality inspection vouchers: input (IQC), in-process (PQC), and output (OQC). The three screens have a similar structure, differing in the inspection point and the source voucher.

---

### Input Quality Control (IQC Check)

**When to use:** Inspect the quality of purchased goods on receipt, linked to the purchase receipt. The IQC result is the basis for accepting goods into the warehouse or returning them to the vendor.

> **Business example:** IQC voucher dated 18/05/2026 for lot NVL001 received under PO26/050015 — 1,000 kg inspected, 980 kg passed, 20 kg defective (NG) due to mold.

<figure><img src="../.gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>

Go to **Menu → Quality Control → IQC**. Steps:

1. Click **New**, select the **source receipt/PO** or the **item** to inspect (F3).
2. Enter the **Inspected quantity**, **Passed quantity**, **Defect quantity (NG)** and select the **Defect type** from the list.
3. Record the **Pass / Fail** conclusion and notes.
4. Click **Save**.

- **Function buttons:** New / Save / Copy / Delete; Print inspection voucher; Import from Excel if available.

> **Note:** Goods that have not passed IQC or are concluded as NG are handled per procedure (held, returned to vendor) before being officially received.

---

### In-process Quality Control (PQC Check)

**When to use:** Inspect quality during production, by operation or manufacturing order, to detect defects early before the finished good is completed.

Go to **Menu → Quality Control → PQC**. Select the **Manufacturing order / operation** to inspect, enter the inspected quantity, passed/defect quantity and defect type, record the conclusion, then **Save**.

> **Note:** The PQC result helps decide whether to move to the next operation or stop to handle defects.

---

### Output Quality Control (OQC Check)

**When to use:** Inspect the quality of output finished goods before finished goods receipt or delivery. The OQC result is the basis for accepting finished goods.

> **Business example:** OQC voucher for the TP001 finished goods lot of order MO26/050003 — 1,000 products inspected, 995 passed, 5 defective.

<figure><img src="../.gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure>

Go to **Menu → Quality Control → OQC**. Select the **Manufacturing order / finished goods lot**, enter the inspected quantity, passed/defect quantity and defect type, record the conclusion, then **Save**.

> **Note:** Finished goods concluded as NG are separated for handling (rework, scrap) before goods receipt or delivery.
