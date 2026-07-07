# Inventory Accounting & Costing (IA)

The Inventory Accounting & Costing group handles the accounting side of inventory and production costing: approving/closing inventory data for accounting, configuring allocation bases (working hours, machine hours), running inventory/product costing, and the COGS, costing, and WIP reports. This is the bridge between the Inventory and Production modules and the General Ledger (GL).

### Structure

- **Approval/closing:** Inventory Approval.
- **Costing configuration:** Working-hours configuration, Machine-hours configuration.
- **Processing:** Process Inventory (Inventory Process).
- **Reports:** Inventory status (at cost), Receipt-issue-balance movement (at cost), Item detail, Costing sheet, Product cost, WIP valuation, COGS–revenue detail/summary, Sales/purchase detail... (see the Reports page).

### Purpose

- After the Inventory module records receipts/issues and the Production module records production, this group **computes COGS/costing** for the period and closes the data for the financial statements.
- The costing results are used for the COGS reports, costing reports, and inventory–GL reconciliation.

> **Note:** Product costing depends on the method and specific configuration of each business. The content below describes the general framework; the detailed steps should be confirmed against the actual process. Screenshots to be provided.

> **Costing method:** The system computes **phase-based costing (by operation)**, costing issues/on-hand quantities by **monthly weighted average** or **moving weighted average**; production costs are allocated to products by one of these bases: completed output, material cost (621), working hours, machine hours, standard (BOM), or standard quantity. For details see the **Process Inventory** page.
