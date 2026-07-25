# ERPNext → Payload CMS Porting Plan

## Overview

This document is the complete creation plan for porting Frappe ERPNext functionality into our Payload CMS ecommerce application. The goal is to build a full-featured ERP + ecommerce system using Payload CMS as the backend and Next.js as the frontend.

## Architecture

| Frappe ERPNext | Payload CMS + Next.js |
|---|---|
| Doctype | Collection |
| DocType JSON schema | Collection fields config |
| Python Server Script | `hooks` (beforeChange, afterChange, etc.) |
| Print Format (Jinja) | Next.js page component |
| Frappe REST API | Payload Local/REST/GraphQL API |
| Role-based permissions | Access Control (collection/field/doc-level) |
| Workflow (state machine) | Status field + hook validation |
| Child Table (Table field) | Array field or nested doc |
| Report | Next.js page with server-side queries |
| Dashboard Chart | Custom Next.js component |
| Server Script | Endpoint or hook |
| Scheduled Job | Next.js cron / background task |

## Phases

### Phase 1: Core Infrastructure (Week 1)
**Goal**: Base collections, auth, and admin setup

#### 1.1 — Enhanced Users Collection
Port Frappe's User + Roles + Permission system.

| Frappe Doctype | Payload Field | Notes |
|---|---|---|
| User | `name` (text) | Auto |
| User | `email` (email, unique) | Login |
| User | `password` (text) | Hashed |
| User | `full_name` (text) | Display name |
| User | `role` (relationship → Role) | Can be multi |
| User | `phone` (text) | |
| User | `mobile_no` (text) | |
| User | `company` (relationship → Company) | Default company |
| User | `enabled` (checkbox) | Active status |
| Role | `name` (text) | Admin, Sales, Accounts, etc. |
| Role | `description` (text) | |
| Role Permission | `role` (relationship) | |
| Role Permission | `document_type` (text) | |
| Role Permission | `read`, `create`, `write`, `delete` | |

#### 1.2 — Company
| Frappe Field | Payload Field |
|---|---|
| `company_name` | `name` (text) |
| `abbr` (abbr) | `abbr` (text, unique) |
| `country` | `country` (text) |
| `currency` | `currency` (select: INR, USD, EUR, etc.) |
| `default_warehouse` | `defaultWarehouse` (relationship → Warehouse) |
| `default_account` | `defaultAccount` |
| `bank_account` | `bankAccount` (relationship → Bank Account) |
| `address` | `address` (group with street, city, state, zip, country) |
| `phone` | `phone` (text) |
| `email` | `email` (text) |
| `tax_id` | `taxId` (text) |
| `credit_limit` | `creditLimit` (number) |

#### 1.3 — Item Group (Category tree)
| Frappe Field | Payload Field |
|---|---|
| `item_group_name` | `name` (text) |
| `parent_item_group` | `parent` (relationship → Item Group, self-referencing) |
| `description` | `description` (text) |
| `is_group` | `isGroup` (checkbox) |
| `lft`, `rgt` | (tree structure managed by hooks) |

#### 1.4 — Warehouse
| Frappe Field | Payload Field |
|---|---|
| `warehouse_name` | `name` (text) |
| `parent_warehouse` | `parent` (relationship → Warehouse) |
| `company` | `company` (relationship → Company) |
| `is_group` | `isGroup` (checkbox) |

### Phase 2: CRM & Sales (Week 2)
**Goal**: Customer management, leads, quotes, orders

#### 2.1 — Lead
| Frappe Field | Payload Field |
|---|---|
| `lead_name` | `leadName` (text) |
| `company_name` | `companyName` (text) |
| `email_id` | `email` (email) |
| `mobile_no` | `mobile` (text) |
| `source` | `source` (select: Website, Phone, Referral, etc.) |
| `status` | `status` (select: Open, Converted, Lost) |
| `notes` | `notes` (textarea) |
| `territory` | `territory` (relationship → Territory) |

#### 2.2 — Customer (extend Users)
| Frappe Field | Payload Field |
|---|---|
| `customer_name` | `customerName` (text) |
| `email_id` | `email` (email) |
| `mobile_no` | `mobile` (text) |
| `customer_type` | `customerType` (select: Company, Individual) |
| `customer_group` | `customerGroup` (relationship → Customer Group) |
| `territory` | `territory` (relationship → Territory) |
| `tax_id` | `taxId` (text) |
| `credit_limit` | `creditLimit` (number) |
| `default_price_list` | `defaultPriceList` (relationship → Price List) |

#### 2.3 — Territory
| Frappe Field | Payload Field |
|---|---|
| `territory_name` | `name` (text) |
| `parent_territory` | `parent` (self-ref) |
| `is_group` | `isGroup` (checkbox) |

#### 2.4 — Customer Group
| Frappe Field | Payload Field |
|---|---|
| `customer_group_name` | `name` (text) |
| `parent_customer_group` | `parent` (self-ref) |
| `is_group` | `isGroup` (checkbox) |

#### 2.5 — Quotation (Quote / Sales Order Pre-cursor)
| Frappe Field | Payload Field |
|---|---|
| `quotation_to` | `quotationTo` (select: Customer, Lead) |
| `party_name` | `partyName` (relationship → Customer or Lead) |
| `order_date` | `orderDate` (date) |
| `valid_till` | `validTill` (date) |
| `status` | `status` (select: Draft, Submitted, Accepted, Declined) |
| `items` (child table) | `items` (array) with: product, qty, rate, amount |
| `taxes` (child table) | `taxes` (array) |
| `grand_total` | `grandTotal` (number) |
| `total` | `total` (number) |

#### 2.6 — Sales Order
| Frappe Field | Payload Field |
|---|---|
| `customer` | `customer` (relationship → Customer) |
| `order_date` | `orderDate` (date) |
| `delivery_date` | `deliveryDate` (date) |
| `status` | `status` (select: Draft, Submitted, To Deliver, Completed, Cancelled) |
| `items` | `items` (array) |
| `taxes` | `taxes` (array) |
| `grand_total` | `grandTotal` (number) |
| `total` | `total` (number) |
| `advance_paid` | `advancePaid` (number) |
| `outstanding_amount` | `outstandingAmount` (number) |

#### 2.7 — Delivery Note
| Frappe Field | Payload Field |
|---|---|
| `customer` | `customer` (relationship) |
| `delivery_date` | `deliveryDate` (date) |
| `status` | `status` |
| `items` | `items` (array) |
| `total_qty` | `totalQty` (number) |
| `grand_total` | `grandTotal` (number) |

### Phase 3: Purchasing & Suppliers (Week 3)

#### 3.1 — Supplier
| Frappe Field | Payload Field |
|---|---|
| `supplier_name` | `supplierName` (text) |
| `supplier_type` | `supplierType` (select) |
| `supplier_group` | `supplierGroup` (relationship → Supplier Group) |
| `email_id` | `email` (email) |
| `mobile_no` | `mobile` (text) |
| `tax_id` | `taxId` (text) |
| `credit_limit` | `creditLimit` (number) |
| `payment_terms` | `paymentTerms` (relationship → Payment Terms Template) |

#### 3.2 — Purchase Order
| Frappe Field | Payload Field |
|---|---|
| `supplier` | `supplier` (relationship → Supplier) |
| `order_date` | `orderDate` (date) |
| `schedule_date` | `scheduleDate` (date) |
| `status` | `status` |
| `items` | `items` (array) |
| `taxes` | `taxes` (array) |
| `grand_total` | `grandTotal` (number) |
| `total` | `total` (number) |

#### 3.3 — Purchase Receipt
| Frappe Field | Payload Field |
|---|---|
| `supplier` | `supplier` (relationship) |
| `receipt_date` | `receiptDate` (date) |
| `status` | `status` |
| `items` | `items` (array) |

### Phase 4: Accounting & Finance (Week 4)

#### 4.1 — Account (GL Account)
| Frappe Field | Payload Field |
|---|---|
| `account_name` | `name` (text) |
| `parent_account` | `parent` (self-ref) |
| `account_type` | `accountType` (select: Bank, Cash, Receivable, Payable, Income, Expense, etc.) |
| `root_type` | `rootType` (select: Asset, Liability, Equity, Income, Expense) |
| `company` | `company` (relationship) |
| `is_group` | `isGroup` (checkbox) |
| `account_number` | `accountNumber` (text) |

#### 4.2 — Journal Entry
| Frappe Field | Payload Field |
|---|---|
| `voucher_date` | `voucherDate` (date) |
| `posting_date` | `postingDate` (date) |
| `accounts` (child table) | `accounts` (array: account, debit, credit, party, party_type) |
| `total_debit` | `totalDebit` (number) |
| `total_credit` | `totalCredit` (number) |
| `status` | `status` |

#### 4.3 — Sales Invoice
| Frappe Field | Payload Field |
|---|---|
| `customer` | `customer` (relationship) |
| `invoice_date` | `invoiceDate` (date) |
| `due_date` | `dueDate` (date) |
| `status` | `status` (Draft, Submitted, Paid, Overdue, Cancelled) |
| `items` | `items` (array) |
| `taxes` | `taxes` (array) |
| `grand_total` | `grandTotal` (number) |
| `total_amount` | `totalAmount` (number) |
| `outstanding_amount` | `outstandingAmount` (number) |

#### 4.4 — Payment Entry
| Frappe Field | Payload Field |
|---|---|
| `payment_type` | `paymentType` (select: Receive, Pay, Internal Transfer) |
| `party_type` | `partyType` (select: Customer, Supplier) |
| `party` | `party` (text — dynamic) |
| `paid_amount` | `paidAmount` (number) |
| `received_amount` | `receivedAmount` (number) |
| `source_exchange_rate` | `sourceExchangeRate` (number) |
| `target_exchange_rate` | `targetExchangeRate` (number) |
| `reference_no` | `referenceNo` (text) |
| `status` | `status` |

#### 4.5 — Bank Account
| Frappe Field | Payload Field |
|---|---|
| `bank_name` | `bankName` (text) |
| `account_number` | `accountNumber` (text, unique) |
| `is_default` | `isDefault` (checkbox) |
| `company` | `company` (relationship) |

#### 4.6 — Pricing / Price List
| Frappe Field | Payload Field |
|---|---|
| `price_list_name` | `name` (text) |
| `currency` | `currency` (select) |
| `buying` | `buying` (checkbox) |
| `selling` | `selling` (checkbox) |
| Price List Item | `items` array with: item_code, price_list_rate, uom |

### Phase 5: Inventory & Manufacturing (Week 5)

#### 5.1 — Item (Product core)
Already covered by ecommerce Products collection with these extensions:

| Frappe Field | Payload Field |
|---|---|
| `item_code` | `name` (text) |
| `item_name` | `itemName` (text) |
| `item_group` | `itemGroup` (relationship → Item Group) |
| `stock_uom` | `stockUom` (text: Nos, Kg, Ltr, etc.) |
| `is_stock_item` | `isStockItem` (checkbox) |
| `has_variants` | `hasVariants` (checkbox) |
| `variant_of` | `variantOf` (relationship → Item) |
| `opening_stock` | `openingStock` (number) |
| `valuation_rate` | `valuationRate` (number) |
| `standard_rate` | `standardRate` (number) |
| `image` | `image` (upload → media) |
| `description` | `description` (text) |
| `weight_per_unit` | `weightPerUnit` (number) |
| `taxes` | `taxes` (array) |
| `item_defaults` | `defaults` (array with warehouse, price list, etc.) |

#### 5.2 — Item Variant (for variant products)
| Frappe Field | Payload Field |
|---|---|
| `variant_of` | `variantOf` (relationship → Item) |
| `item_code` | `name` (text) |
| `item_name` | `itemName` (text) |
| `variant_based_on` | `variantBasedOn` (select: Item Attribute, Item Variant Field) |
| `attributes` | `attributes` (array of attr name + value) |
| `standard_rate` | `standardRate` (number) |
| `opening_stock` | `openingStock` (number) |

#### 5.3 — Warehouse (already in Phase 1)

#### 5.4 — Stock Entry (Inventory movement)
| Frappe Field | Payload Field |
|---|---|
| `stock_entry_type` | `stockEntryType` (select: Material Issue, Material Receipt, Material Transfer, Manufacture, etc.) |
| `from_warehouse` | `fromWarehouse` (relationship → Warehouse) |
| `to_warehouse` | `toWarehouse` (relationship → Warehouse) |
| `items` | `items` (array: item_code, qty, uom, basic_rate, basic_amount) |
| `total_amount` | `totalAmount` (number) |
| `status` | `status` |
| `posting_date` | `postingDate` (date) |

#### 5.5 — Stock Reconciliation
| Frappe Field | Payload Field |
|---|---|
| `warehouse` | `warehouse` (relationship) |
| `item_code` | `itemCode` (relationship → Item) |
| `actual_qty` | `actualQty` (number) |
| `valuation_rate` | `valuationRate` (number) |
| `qty` | `qty` (number) |

#### 5.6 — BOM (Bill of Materials)
| Frappe Field | Payload Field |
|---|---|
| `item` | `item` (relationship → Item) |
| `item_name` | `itemName` (text) |
| `revision` | `revision` (text) |
| `is_default` | `isDefault` (checkbox) |
| `rm_cost_as_per` | `rmCostAsPer` (select: Valuated Rate, Last Purchase Rate) |
| `items` (child table) | `items` (array: item_code, qty, uom, rate, amount) |
| `scrap_items` (child table) | `scrapItems` (array) |
| `total_cost` | `totalCost` (number) |
| `with_operations` | `withOperations` (checkbox) |
| `operations` (child table) | `operations` (array: operation, workstation, time_in_mins, hourly_rate, base_hourly_rate) |

#### 5.7 — Work Order
| Frappe Field | Payload Field |
|---|---|
| `production_item` | `productionItem` (relationship → Item) |
| `qty` | `qty` (number) |
| `started_qty` | `startedQty` (number) |
| `produced_qty` | `producedQty` (number) |
| `material_transferred_for_manufacturing` | `materialTransferredQty` (number) |
| `status` | `status` (Draft, Submitted, In Process, Completed, Stopped, Closed) |
| `planned_start_date` | `plannedStartDate` (date) |
| `planned_end_date` | `plannedEndDate` (date) |
| `workstation` | `workstation` (relationship → Workstation) |
| `bom_no` | `bomNo` (relationship → BOM) |
| `stock_entries` (child table) | `stockEntries` (array) |
| `operations` (child table) | `operations` (array) |

#### 5.8 — Workstation
| Frappe Field | Payload Field |
|---|---|
| `workstation_name` | `name` (text) |
| `workstation_type` | `workstationType` (select: Machine, Worker) |
| `hour_rate` | `hourRate` (number) |
| `status` | `status` (active, inactive) |
| `warehouse` | `warehouse` (relationship) |

#### 5.9 — Quality Management
| Frappe Field | Payload Field |
|---|---|
| `quality_inspection_template` | Template collection |
| `quality_inspection` | Inspection collection with: item_code, inspection_type, status, readings (array) |
| `quality_goal` | Goal collection |

### Phase 6: Ecommerce Integration (Week 6)
**Goal**: Integrate ERP inventory/sales with existing ecommerce plugin

Ecommerce plugin already installed with: Products, Cart, Orders, Checkout, Stripe.

#### 6.1 — Sync ERP Products with Ecommerce Products
| ERPNext Field | Ecommerce Field |
|---|---|
| Item has_variants=true | Product variantOptions field |
| Item standard_rate | Product priceInUSD |
| Item image | Product gallery |
| Item is_stock_item | Product track inventory flag |
| Stock Entry (material receipt) | Product inventory count |
| Item Opening Stock | Product opening inventory |

#### 6.2 — Ecommerce Order → ERPNext Sales Order
When an ecommerce order is placed, automatically create a Sales Order in ERPNext collections.

#### 6.3 — Payment Integration
Stripe payments already set up. Add Payment Entry creation when payment succeeds:
- Create Payment Entry document
- Link to Sales Order
- Update status

#### 6.4 — Customer Sync
Ecommerce customers → ERPNext Customer (auto-create on first order)

### Phase 7: Reporting & Analytics (Week 7)
**Goal**: Next.js report pages that query Payload data

#### 7.1 — Reports (as Next.js pages)
| Frappe Report | Payload Source | Next.js Page |
|---|---|---|
| Sales Register | Sales Orders + Payment Entries | `/reports/sales-register` |
| Purchase Register | Purchase Orders + Receipts | `/reports/purchase-register` |
| Stock Balance | Stock Entries + Items | `/reports/stock-balance` |
| Accounts Receivable | Sales Invoices | `/reports/receivable` |
| Accounts Payable | Purchase Invoices | `/reports/payable` |
| General Ledger | Journal Entries + Accounts | `/reports/gl` |
| Income Statement | GL + Accounts | `/reports/income-statement` |
| Balance Sheet | GL + Accounts | `/reports/balance-sheet` |
| Sales by Customer | Sales Orders | `/reports/sales-by-customer` |
| Sales by Item | Sales Order Items | `/reports/sales-by-item` |
| Inventory Valuation | Stock Entries + Items | `/reports/inventory-valuation` |

#### 7.2 — Chart Components
Reusable chart components using Chart.js or Recharts:
- Sales chart (line/bar)
- Inventory chart (bar)
- Revenue by item (pie)
- Receivable aging (bar)

#### 7.3 — Dashboard
```tsx
// app/(app)/dashboard/page.tsx
// Queries all collections and shows summary cards + charts
```

### Phase 8: HR & Payroll (Week 8)

#### 8.1 — Employee (extends Users)
| Frappe Field | Payload Field |
|---|---|
| `employee_name` | `employeeName` (text) |
| `employee_number` | `employeeNumber` (text, unique) |
| `date_of_joining` | `dateOfJoining` (date) |
| `department` | `department` (relationship → Department) |
| `designation` | `designation` (relationship → Designation) |
| `company` | `company` (relationship → Company) |
| `date_of_birth` | `dateOfBirth` (date) |
| `gender` | `gender` (select) |
| `blood_group` | `bloodGroup` (text) |
| `status` | `status` (Active, Inactive, Left) |

#### 8.2 — Department
| Frappe Field | Payload Field |
|---|---|
| `department_name` | `name` (text) |
| `parent_department` | `parent` (self-ref) |
| `company` | `company` (relationship) |

#### 8.3 — Leave Application
| Frappe Field | Payload Field |
|---|---|
| `employee` | `employee` (relationship) |
| `leave_type` | `leaveType` (relationship → Leave Type) |
| `from_date` | `fromDate` (date) |
| `to_date` | `toDate` (date) |
| `total_days` | `totalDays` (number) |
| `status` | `status` (Draft, Submitted, Approved, Rejected) |
| `leave_approver` | `leaveApprover` (relationship → User) |

#### 8.4 — Leave Type
| Frappe Field | Payload Field |
|---|---|
| `leave_type_name` | `name` (text) |
| `max_days_allowed` | `maxDaysAllowed` (number) |
| `carry_forward` | `carryForward` (checkbox) |
| `is_encashment` | `isEncashment` (checkbox) |

### Phase 9: Projects & Maintenance (Week 9)

#### 9.1 — Project
| Frappe Field | Payload Field |
|---|---|
| `project_name` | `name` (text) |
| `project_type` | `projectType` (select) |
| `customer` | `customer` (relationship) |
| `status` | `status` (Open, Completed, Cancelled) |
| `expected_start_date` | `expectedStartDate` (date) |
| `expected_end_date` | `expectedEndDate` (date) |
| `tasks` | `tasks` (child → Tasks) |
| `project_template` | `projectTemplate` (relationship → Project Template) |

#### 9.2 — Task
| Frappe Field | Payload Field |
|---|---|
| `subject` | `subject` (text) |
| `project` | `project` (relationship → Project) |
| `status` | `status` (Open, In Progress, Completed, Cancelled) |
| `priority` | `priority` (select: Low, Medium, High, Urgent) |
| `exp_start_date` | `startDate` (date) |
| `exp_end_date` | `endDate` (date) |
| `progress` | `progress` (number: 0-100) |
| `is_group` | `isGroup` (checkbox) |
| `parent_task` | `parent` (self-ref → Task) |

#### 9.3 — Maintenance Schedule & Visit
| Frappe Field | Payload Field |
|---|---|
| `maintenance_type` | `maintenanceType` (select) |
| `scheduled_date` | `scheduledDate` (date) |
| `status` | `status` (Scheduled, Completed, Cancelled) |
| `maintenance_detail` | `details` (text) |

### Phase 10: Quality, Assets & Other (Week 10)

#### 10.1 — Quality Management
- Quality Inspection Template
- Quality Inspection
- Quality Goal
- Quality Procedure

#### 10.2 — Assets
- Asset (Asset register)
- Asset Category
- Asset Maintenace
- Asset Movement
- Asset Repair
- Asset Value Adjustment
- Depreciation Schedule

#### 10.3 — Communication & ToDo
- Communication (Notes, Chat)
- ToDo (Task management)
- Activity Log
- Email Queue
- Notification Settings

#### 10.4 — CRM Extended
- Opportunity
- Engagement Plan
- Opportunity Item
- Contract (Sales contract)
- Installation Note
- Delivery Trip
- Sales Person
- Territory

### Phase 11: Portals & Multi-tenancy (Week 11)

#### 11.1 — Customer Portal
- Portal settings
- Customer-facing views (orders, invoices, payments, support)
- Portal menu items
- Portal users (customers logging in)

#### 11.2 — Website (Marketing Pages)
- Web Page (already covered by Pages collection)
- Website Settings
- Web Template
- Website Route (URL routing)
- Blog Post
- Blog Category
- Newsletter

### Phase 12: Integrations & API (Week 12)

#### 12.1 — Custom API Endpoints
- `/api/erp/sync-order` (ecommerce → ERP order sync)
- `/api/erp/check-stock` (check inventory)
- `/api/erp/customer-portal` (customer dashboard data)
- `/api/erp/reports/*` (all report endpoints)

#### 12.2 — Webhook Integrations
- Stripe webhook → create Payment Entry
- Shipping webhook → update Delivery Note
- Email webhook → create Communication

#### 12.3 — Scheduled Jobs
- Stock reconciliation (auto)
- Aging report update (daily)
- Credit limit check (before order)
- Payment reminder (daily)
- Low stock alert (daily)

## Collection Summary (Total: ~60 collections)

| Module | Collections | Count |
|---|---|---|
| Core (Admin, Auth) | User, Role, Role Permission, Session | 4 |
| Company & Settings | Company, Item Group, Territory, Customer Group, Price List, Payment Terms | 6 |
| CRM | Lead, Opportunity, Customer | 3 |
| Sales | Quotation, Sales Order, Delivery Note, Sales Invoice | 4 |
| Purchasing | Supplier, Purchase Order, Purchase Receipt, Purchase Invoice | 4 |
| Accounting | Account, Journal Entry, Sales/Purchase Invoice, Payment Entry, Bank Account | 5 |
| Inventory | Item, Item Variant, Stock Entry, Stock Reconciliation, Warehouse | 5 |
| Manufacturing | BOM, Work Order, Workstation, Quality Inspection | 4 |
| Projects | Project, Task, Project Template | 3 |
| HR | Employee, Department, Leave Application, Leave Type | 4 |
| Quality | Quality Template, Quality Inspection, Quality Goal | 3 |
| Assets | Asset, Asset Category, Asset Movement, Asset Maintenance | 4 |
| Support | Ticket, Issue, Support Settings | 3 |
| Website | Web Page, Web Post, Newsletter, Blog Category | 4 |
| Ecommerce | Product (existing), Cart (existing), Order (existing), Payment (existing) | 4 |
| Reporting | (Next.js pages, not collections) | N/A |
| **Total** | | **~60** |

## Implementation Rules

### Naming Convention
- Frappe `item_code` → Payload `itemCode` (camelCase)
- Frappe `stock_uom` → Payload `stockUom`
- Frappe `parent_item_group` → Payload `parentItemGroup`
- Collection slugs: lowercase singular (e.g., `sales-order`, `purchase-order`)
- Field names: camelCase always

### Data Types Mapping
| Frappe | Payload |
|---|---|
| Data | `text` |
| Link | `relationship` |
| Int | `number` |
| Float | `number` |
| Currency | `number` |
| Percent | `number` (0-100) |
| Date | `date` |
| Datetime | `date` (with time) |
| Time | `text` (HH:MM) |
| Check | `checkbox` |
| Select | `select` |
| Text | `textarea` |
| Small Text | `text` |
| Long Text | `textarea` with large height |
| Code | `code` |
| Email | `email` |
| Phone | `text` |
| URL | `text` (URL format) |
| Table | `array` |
| Attach | `upload` |
| Attach Image | `upload` |
| Barcode | `text` |
| Color | `text` |
| Read Only | `text` (admin-only) |
| Heading | (render as admin section heading) |
| Section Break | (array grouping) |
| Column Break | (grouping within array) |

### Priority Order
1. **Phase 1** must be done first (auth + company + items)
2. **Phase 2-3** can be done in parallel (Sales + Purchasing)
3. **Phase 4** depends on Phase 2-3 (accounting needs orders)
4. **Phase 5** depends on Phase 1+4 (inventory needs items + accounts)
5. **Phase 6** depends on Phase 5+2 (ecommerce sync needs inventory + sales)
6. **Phases 7-12** can work incrementally as data grows

## Migration Strategy

### From Frappe to Payload
1. Export Frappe doctypes as JSON (`frappe export-fixtures` or direct DB dump)
2. Write migration scripts (`scripts/migrate-*.ts`) to transform
3. Run migration to Payload collections via API
4. Validate with compare scripts

### Script Example
```ts
// scripts/migrate-employees.ts
const frappeEmps = await fetch('https://frappe-instance/api/method/frappe.desk.reportview.get', { 
  params: { doctype: 'Employee', fields: ['*'] }
}).then(r => r.json())

for (const emp of frappeEmps.message) {
  await payload.create({
    collection: 'employees',
    data: {
      employeeName: emp.employee_name,
      employeeNumber: emp.employee_number,
      dateOfJoining: emp.date_of_joining,
      // ... map all fields
    },
  })
}
```

## File Structure (Expected Final)

```
erpnext/
├── src/
│   ├── collections/
│   │   ├── index.ts                    # All collections export
│   │   ├── Users/index.ts              # Auth + roles
│   │   ├── Roles/index.ts              # Role management
│   │   ├── Companies/index.ts          # Company master
│   │   ├── Customers/index.ts          # Customer master  
│   │   ├── Suppliers/index.ts          # Supplier master
│   │   ├── Items/index.ts              # Product master (with variants)
│   │   ├── ItemGroups/index.ts         # Category tree
│   │   ├── Warehouses/index.ts         # Warehouse master
│   │   ├── StockEntries/index.ts       # Inventory movements
│   │   ├── BOMs/index.ts               # Bills of materials
│   │   ├── WorkOrders/index.ts         # Manufacturing orders
│   │   ├── SalesOrders/index.ts        # Sales orders
│   │   ├── PurchaseOrders/index.ts      # Purchase orders
│   │   ├── SalesInvoices/index.ts       # Sales invoices
│   │   ├── PurchaseInvoices/index.ts    # Purchase invoices
│   │   ├── PaymentEntries/index.ts      # Payments
│   │   ├── JournalEntries/index.ts      # GL entries
│   │   ├── Accounts/index.ts            # GL accounts
│   │   ├── Leads/index.ts               # CRM leads
│   │   ├── Quotations/index.ts          # Sales quotes
│   │   ├── DeliveryNotes/index.ts       # Delivery notes
│   │   ├── Projects/index.ts            # Projects
│   │   ├── Tasks/index.ts               # Tasks
│   │   ├── Employees/index.ts           # HR employees
│   │   ├── Departments/index.ts         # Org structure
│   │   ├── LeaveApplications/index.ts   # Leave management
│   │   ├── LeaveTypes/index.ts          # Leave types
│   │   ├── Tickets/index.ts             # Support tickets
│   │   ├── Assets/index.ts              # Fixed assets
│   │   ├── QualityInspections/index.ts  # QA
│   │   └── Communications/index.ts      # Notes/logs
│   ├── app/(app)/                       # Frontend pages
│   │   ├── (crm)/                       # CRM pages
│   │   ├── (sales)/                     # Sales pages
│   │   ├── (purchase)/                  # Purchasing pages
│   │   ├── (inventory)/                 # Inventory pages
│   │   ├── (accounting)/                # Accounting pages
│   │   ├── (hr)/                        # HR pages
│   │   ├── (projects)/                  # Project pages
│   │   ├── (reports)/                   # Report pages
│   │   ├── (admin-portal)/             # Customer portal
│   │   └── (ecommerce)/                # Shop pages (existing)
│   ├── endpoints/                       # Custom API endpoints
│   ├── fields/                          # Reusable field factories
│   ├── hooks/                           # Shared hooks
│   ├── blocks/                          # Layout blocks (existing)
│   └── plugins/                         # Plugins config
├── .claude/skills/
│   ├── payload/SKILL.md
│   └── frappe/SKILL.md
├── LEARNING-PLAN.md
└── CREATION-PLAN.md                     ← This file
```

## Risk & Dependencies

- **Complexity**: ERPNext has 200+ doctypes; scope this project to "ERP essentials" first (Phases 1-6) and expand later
- **Data migration**: Use Frappe's REST API or database export, write transformation scripts
- **Custom code**: Frappe server scripts need to be rewritten as Payload hooks
- **Print formats**: Frappe print formats (Python/Jinja) become Next.js page components
- **Permissions**: Frappe roles/permissions map to Payload access control (document-level RBAC)
- **Currency handling**: Frappe multi-currency is complex; start with single currency setup
- **Multi-warehouse**: Stock management gets complex; start with single warehouse
- **Testing**: Each collection should have seed data scripts for testing

## Success Criteria

- [ ] Payload admin panel with all ERPNext doc types accessible
- [ ] Auth system with roles: Admin, Sales, Accounts, Warehouse, Customer
- [ ] Full sales cycle: Lead → Quotation → Sales Order → Delivery → Invoice
- [ ] Full purchase cycle: Supplier → Purchase Order → Receipt → Invoice → Payment
- [ ] Inventory: Item + Warehouse + Stock Entry + Stock Reconciliation
- [ ] Manufacturing: BOM + Work Order + Workstation
- [ ] Ecommerce integrated with ERP inventory/sales
- [ ] 10+ reports as Next.js pages
- [ ] Customer portal for order/invoice tracking
- [ ] HR: Employee + Leave management
- [ ] Projects with task management
- [ ] Quality management (basic)
- [ ] Asset register
- [ ] All data migratable from Frappe export
