# Master Data Module

The Master Data module manages all of the foundational lists in the ERP system: business partners (customers, vendors), goods/items, units of measure, taxes, currencies, warehouses, production operations, quality lists, and voucher types. This is shared data that the operational modules (Sales, Purchasing, Inventory, Production, Quality Control) reference when creating vouchers.

### Purpose

Master data must be declared **before** you begin entering operational data. For example: you must have a customer code before you can create a sales order; you must have an item code and a unit of measure before you can create an inventory slip. Declaring data in a standardized, consistent way keeps data coherent throughout the system and ensures accurate reporting.

### List of catalogs

Each list is a separate screen (one file). They are grouped by topic for easy lookup:

- **Partners:** Customer list, Sub-customer setup, Vendor list.
- **Goods:** Item list, Class, Category, Item group, Unit of measure, Unit group, Minimum order quantity (MOQ), Packing specification.
- **Finance & vouchers:** Tax list, Currency list, Payment terms, Cost center, Movement type, Purchase order type, Sale order type, Issue type.
- **Warehouse & production:** Site list, Location, Plant list, Operation list, Work center, Shift, BOM version.
- **Quality:** Quality control group, Defect list, AQL list, QD list.
- **Others:** Posting account access rights, Report setup.

### Common operations on a list

The list screens all work in a similar way:

1. Open the list you want to declare under **Menu → Master data**.
2. Click **New**, enter the code and the required information, then **Save**.
3. Select a row to **Edit** or **Delete** (if no related data has been generated yet).
4. Use **Import from Excel** (where available) to declare in bulk, and **Export Excel** to export.

- **Shortcut:** **F3** opens a selection list in fields that link to another list.

> **Note:** List codes (customer code, item code, etc.) should follow a consistent convention and be changed as little as possible once vouchers have been generated, because the code is used to link data across the entire system.
