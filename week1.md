# Week 1: Purchase Module Implementation

## Purchase Module Overview

The Purchase module in Frappe ERPNext handles all procurement operations: requesting quotes, ordering from suppliers, receiving goods, and paying invoices. This is the backbone of inventory-based businesses.

## ERPNext Doctypes → Payload Collections Mapping

### 1. Supplier (Master Data)

**Frappe doctype**: `buying/doctype/supplier/supplier.json`

| Frappe Field | Payload Field | Type | Required | Notes |
|---|---|---|---|---|
| supplier_name | supplierName | text | ✅ | Unique, used as title |
| supplier_group | supplierGroup | relationship → SupplierGroup | ❌ | Category |
| supplier_type | supplierType | select | ❌ | Vendor, Manufacturer |
| tax_id | taxId | text | ❌ | GST/VAT number |
| mobile_no | mobileNo | text | ❌ | |
| email_id | email | email | ❌ | |
| website | website | text | ❌ | |
| primary_address | primaryAddress | text | ❌ | |
| primary_contact | primaryContact | relationship → Contact | ❌ | Separate Contact collection |
| payment_terms | paymentTerms | relationship → PaymentTermsTemplate | ❌ | Net 30, etc. |
| credit_limit | creditLimit | number | ❌ | |
| is_internal_supplier | isInternalSupplier | checkbox | ❌ | |
| disabled | disabled | checkbox | ❌ | Soft disable |
| notes | notes | textarea | ❌ | |

**do's**:
- Use `supplierName` as `useAsTitle` in Payload admin
- Add `slugField()` for URL generation
- Use `timestamps: true` for createdAt/updatedAt
- Implement access control: admin-only create/delete, supplier-facing read for their own records

**don'ts**:
- Don't store full address inline — create a separate Address collection with a relationship
- Don't use `naming_series` like Frappe does — use auto-increment or slug instead
- Don't store contact info directly — use a Contact collection with relationship
- Don't forget to add `index: true` on frequently queried fields (email, taxId)

**Payload Collection Config**:
```ts
// src/collections/Suppliers/index.ts
import type { CollectionConfig } from 'payload'
import { slugField } from 'payload'

export const Suppliers: CollectionConfig = {
  slug: 'suppliers',
  admin: {
    useAsTitle: 'supplierName',
    defaultColumns: ['supplierName', 'supplierType', 'email', 'status', 'updatedAt'],
    group: 'Purchasing',
  },
  fields: [
    { name: 'supplierName', type: 'text', required: true, unique: true },
    { name: 'supplierGroup', type: 'relationship', relationTo: 'supplier-groups' },
    { name: 'supplierType', type: 'select', options: ['vendor', 'manufacturer', 'solution_provider', 'reseller'] },
    { name: 'taxId', type: 'text', unique: true, index: true },
    { name: 'email', type: 'email' },
    { name: 'mobileNo', type: 'text' },
    { name: 'website', type: 'text' },
    { name: 'primaryAddress', type: 'group', fields: [
      { name: 'line1', type: 'text' },
      { name: 'city', type: 'text' },
      { name: 'state', type: 'text' },
      { name: 'country', type: 'text' },
      { name: 'zipCode', type: 'text' },
    ]},
    { name: 'paymentTerms', type: 'relationship', relationTo: 'payment-terms' },
    { name: 'creditLimit', type: 'number', min: 0 },
    { name: 'notes', type: 'textarea' },
    { name: 'status', type: 'select', options: ['active', 'inactive', 'blocked'], defaultValue: 'active' },
    { name: 'disabled', type: 'checkbox', defaultValue: false },
    slugField(),
  ],
  timestamps: true,
  access: {
    read: adminOrPublishedStatus,
    create: adminOnly,
    update: adminOnly,
    delete: adminOnly,
  },
  versions: { drafts: true },
}
```

**shadcn Components for Supplier Form/List**:
- `Table` — list view with sortable columns
- `Card` — supplier detail card
- `Form`, `FormField`, `FormItem`, `FormLabel`, `FormControl`, `FormMessage` — create/edit form
- `Input`, `Select`, `Textarea` — field inputs
- `Dialog` — create/edit modal
- `Sheet` — mobile drawer for detail view
- `Badge` — status indicator (active/inactive/blocked)
- `Avatar` — supplier contact avatar
- `DropdownMenu` — actions menu (edit, delete, view)
- `Search` — filter suppliers by name/email/taxId

---

### 2. Purchase Order (Core Transaction)

**Frappe doctype**: `buying/doctype/purchase_order/purchase_order.json` (154 fields)

| Frappe Field | Payload Field | Type | Required | Notes |
|---|---|---|---|---|
| transaction_date | transactionDate | date | ✅ | |
| schedule_date | scheduleDate | date | ❌ | Expected delivery date |
| supplier | supplier | relationship → Supplier | ✅ | |
| supplier_name | supplierName | text (read-only) | ❌ | Auto-populated from supplier |
| company | company | relationship → Company | ✅ | |
| currency | currency | select | ✅ | INR, USD, EUR |
| is_subcontracted | isSubcontracted | checkbox | ❌ | |
| apply_discount | applyDiscount | checkbox | ❌ | |
| discount_amount | discountAmount | number | ❌ | |
| total_qty | totalQty | number (read-only) | ❌ | Sum of all items |
| total | total | number (read-only) | ❌ | Sum of item amounts |
| net_total | netTotal | number (read-only) | ❌ | After discount |
| grand_total | grandTotal | number (read-only) | ❌ | After taxes |
| rounded_total | roundedTotal | number (read-only) | ❌ | |
| in_words | inWords | text (read-only) | ❌ | Auto-calculated |
| status | status | select | ✅ | |
| items (child table) | items | array | ✅ | See below |
| taxes_and_charges | taxesTemplate | relationship → TaxTemplate | ❌ | |
| taxes (child table) | taxes | array | ❌ | Auto-calculated |
| mode_of_payment | modeOfPayment | relationship → PaymentMode | ❌ | |
| advance_paid | advancePaid | number (read-only) | ❌ | |
| outstanding_amount | outstandingAmount | number (read-only) | ❌ | |
| per_billed | perBilled | number (read-only) | ❌ | % invoiced |
| per_received | perReceived | number (read-only) | ❌ | % received |
| letter_head | letterHead | text | ❌ | |
| select_print_heading | printHeading | text | ❌ | |
| language | language | select | ❌ | |
| tc_name | terms | relationship → TermsTemplate | ❌ | |
| terms | terms | textarea | ❌ | |
| naming_series | namingSeries | select | ❌ | PO-#### |

**Purchased Items (Child Table → Array)**:
| Frappe Field | Payload Field | Type |
|---|---|---|
| item_code | itemCode | relationship → Item |
| item_name | itemName | text (read-only, from Item) |
| qty | qty | number (required) |
| uom | uom | select (from Item) |
| stock_uom | stockUom | text (read-only) |
| conversion_factor | conversionFactor | number |
| rate | rate | number (required) |
| price_list_rate | priceListRate | number (read-only) |
| discount_percentage | discountPercent | number |
| discount_amount | discountAmount | number |
| net_rate | netRate | number (calculated: rate - discount) |
| amount | amount | number (calculated: qty × netRate) |
| item_tax_template | taxTemplate | relationship → TaxTemplate |
| base_net_rate | baseNetRate | number |
| base_net_amount | baseNetAmount | number |

**Purchase Taxes & Charges (Child Table → Array)**:
| Frappe Field | Payload Field | Type |
|---|---|---|
| charge_type | chargeType | select (On Net Total, On Other Charges) |
| account_head | accountHead | relationship → Account |
| description | description | text |
| rate | rate | number |
| tax_amount | taxAmount | number (calculated) |
| total | total | number (running total) |
| category | category | select (Tax, Deduction, Total, Validity) |
| add_deduct_tax | addDeductTax | select (Add, Deduct) |

**do's**:
- Use `beforeChange` hook to auto-calculate totals (total, netTotal, grandTotal)
- Use `beforeValidate` hook to set supplierName from supplier relationship
- Lock status transitions: Draft → Submitted → Received → Invoiced → Completed
- Use `afterChange` hook to create stock entries when status changes to Received
- Add `versions` config for draft/submit workflow
- Use `select` with `options` array for status field to restrict valid values
- Index `transactionDate`, `supplier`, `company`, `status` for list view performance

**don'ts**:
- Don't store calculated fields (total, grandTotal, etc.) as user-editable — use hooks to compute
- Don't allow status regression (Submitted → Draft) without admin override
- Don't skip tax calculation — use a `beforeChange` hook
- Don't use Frappe's naming_series — use Payload's auto-id or custom slug
- Don't store `in_words` as user-editable — generate from `grandTotal` in hook
- Don't forget `overrideAccess: false` in Local API calls by users

**Payload Collection Config**:
```ts
// src/collections/PurchaseOrders/index.ts
import type { CollectionConfig } from 'payload'
import { adminOnly, adminOrPublishedStatus } from '@/access'

export const PurchaseOrders: CollectionConfig = {
  slug: 'purchase-orders',
  admin: {
    useAsTitle: 'title',
    defaultColumns: ['title', 'supplier', 'transactionDate', 'total', 'status', 'updatedAt'],
    group: 'Purchasing',
    defaultSort: { field: 'transactionDate', direction: 'desc' },
  },
  fields: [
    // Status field
    { name: 'status', type: 'select', defaultValue: 'draft', options: [
      { label: 'Draft', value: 'draft' },
      { label: 'Submitted', value: 'submitted' },
      { label: 'Return Issued', value: 'return_issued' },
      { label: 'Ordered', value: 'ordered' },
      { label: 'Received', value: 'received' },
      { label: 'Invoiced', value: 'invoiced' },
      { label: 'Completed', value: 'completed' },
      { label: 'Cancelled', value: 'cancelled' },
    ]},
    // Purchase Details
    { name: 'transactionDate', type: 'date', required: true, admin: { position: 'sidebar' } },
    { name: 'scheduleDate', type: 'date', admin: { position: 'sidebar' } },
    // Supplier
    { name: 'supplier', type: 'relationship', relationTo: 'suppliers', required: true },
    { name: 'supplierName', type: 'text', admin: { readOnly: true } },
    // Company
    { name: 'company', type: 'relationship', relationTo: 'companies', required: true },
    // Currency
    { name: 'currency', type: 'select', defaultValue: 'INR', options: ['INR', 'USD', 'EUR', 'GBP'] },
    // Items (Array - child table equivalent)
    { name: 'items', type: 'array', required: true, minRows: 1, fields: [
      { name: 'itemCode', type: 'relationship', relationTo: 'items', required: true },
      { name: 'itemName', type: 'text', admin: { readOnly: true } },
      { name: 'description', type: 'textarea' },
      { name: 'qty', type: 'number', required: true, min: 0 },
      { name: 'uom', type: 'text' },
      { name: 'stockUom', type: 'text', admin: { readOnly: true } },
      { name: 'conversionFactor', type: 'number', defaultValue: 1 },
      { name: 'rate', type: 'number', required: true, min: 0 },
      { name: 'discountPercent', type: 'number', defaultValue: 0, min: 0, max: 100 },
      { name: 'discountAmount', type: 'number', defaultValue: 0, min: 0 },
      { name: 'netRate', type: 'number', admin: { readOnly: true } },
      { name: 'amount', type: 'number', admin: { readOnly: true } },
      { name: 'taxTemplate', type: 'relationship', relationTo: 'tax-templates' },
    ], admin: { initCollapsed: true } },
    // Taxes (Array)
    { name: 'taxes', type: 'array', fields: [
      { name: 'chargeType', type: 'select', options: ['On Net Total', 'On Other Charges'] },
      { name: 'accountHead', type: 'relationship', relationTo: 'accounts' },
      { name: 'description', type: 'text' },
      { name: 'rate', type: 'number' },
      { name: 'taxAmount', type: 'number', admin: { readOnly: true } },
      { name: 'total', type: 'number', admin: { readOnly: true } },
      { name: 'category', type: 'select', options: ['Tax', 'Deduction', 'Total', 'Valibility'] },
      { name: 'addDeductTax', type: 'select', options: ['Add', 'Deduct'] },
    ], admin: { initCollapsed: true } },
    // Totals (Calculated fields - read-only)
    { name: 'totalQty', type: 'number', admin: { readOnly: true, position: 'sidebar' } },
    { name: 'total', type: 'number', admin: { readOnly: true, position: 'sidebar' } },
    { name: 'netTotal', type: 'number', admin: { readOnly: true, position: 'sidebar' } },
    { name: 'discountAmount', type: 'number', admin: { readOnly: true, position: 'sidebar' } },
    { name: 'grandTotal', type: 'number', admin: { readOnly: true, position: 'sidebar' } },
    { name: 'roundedTotal', type: 'number', admin: { readOnly: true, position: 'sidebar' } },
    { name: 'inWords', type: 'text', admin: { readOnly: true, position: 'sidebar' } },
    { name: 'advancePaid', type: 'number', admin: { readOnly: true, position: 'sidebar' } },
    { name: 'outstandingAmount', type: 'number', admin: { readOnly: true, position: 'sidebar' } },
    // Terms
    { name: 'terms', type: 'textarea', label: 'Terms & Conditions' },
    // Naming
    { name: 'namingSeries', type: 'select', options: ['PO-####'] },
  ],
  hooks: {
    beforeChange: [
      async ({ data, operation }) => {
        // Auto-populate supplierName
        if (data.supplier && typeof data.supplier === 'string') {
          const supplier = await req.payload.findByID({ collection: 'suppliers', id: data.supplier })
          if (supplier) data.supplierName = supplier.supplierName
        }
        // Auto-calculate item amounts
        if (data.items) {
          data.items.forEach((item: any) => {
            const discount = (item.rate * (item.discountPercent || 0)) / 100
            item.netRate = item.rate - discount
            item.amount = item.qty * item.netRate
          })
        }
        // Calculate totals
        data.total = data.items?.reduce((s: number, i: any) => s + (i.amount || 0), 0) || 0
        data.netTotal = data.total - (data.discountAmount || 0)
        data.grandTotal = data.netTotal + (data.taxes?.reduce((s: number, t: any) => s + (t.taxAmount || 0), 0) || 0)
        data.roundedTotal = Math.round(data.grandTotal)
        data.inWords = convertToWords(data.grandTotal)
        // Calculate outstanding
        data.outstandingAmount = data.grandTotal - (data.advancePaid || 0)
        return data
      },
    ],
    beforeValidate: [
      async ({ data }) => {
        // Validate status transitions
        const validTransitions: Record<string, string[]> = {
          draft: ['submitted', 'cancelled'],
          submitted: ['ordered', 'cancelled'],
          ordered: ['received', 'cancelled'],
          received: ['invoiced', 'cancelled'],
          invoiced: ['completed'],
          completed: [],
          cancelled: [],
        }
        // ... validation logic
      },
    ],
  },
  access: {
    read: adminOrPublishedStatus,
    create: adminOnly,
    update: adminOnly,
    delete: adminOnly,
  },
  versions: { drafts: { autosave: true }, maxPerDoc: 50 },
  admin: { useAsTitle: 'title' },
}
```

**shadcn Components for Purchase Order List**:
- `Table` with `TableHeader`, `TableBody`, `TableRow`, `TableHead`, `TableCell`
- `Badge` — status indicator (draft=gray, submitted=blue, received=green, cancelled=red)
- `DatePicker` — filter by date range
- `Select` — filter by supplier/status/company
- `Pagination` — paginated list

**shadcn Components for Purchase Order Form**:
- `Form`, `FormField`, `FormItem`, `FormLabel`, `FormControl`, `FormDescription`, `FormMessage`
- `DatePicker` — transactionDate, scheduleDate
- `Select` — supplier, company, currency, status, taxTemplate
- `Input`, `Number` — qty, rate, discount, amounts
- `Button` — submit, cancel, save draft
- `Tabs` — switch between Items, Taxes, Other Info
- `Card`, `CardHeader`, `CardContent`, `CardFooter` — section grouping
- `Alert` — validation errors
- `Separator` — visual dividers between sections
- `ScrollArea` — scrollable item list
- `Sheet` — mobile drawer for item selection modal
- `Command` (Combobox) — searchable item/supplier/account picker
- `Toast` — success/error notifications after save/submit
- `Dialog` — confirm status change (e.g., "Submit this order?")
- `Tooltip` — field hints
- `Collapsible` — collapse/expand tax section

---

### 3. Purchase Receipt (Goods Received)

**Frappe doctype**: `buying/doctype/purchase_receipt/purchase_receipt.json`

This records when goods actually arrive from the supplier against a Purchase Order.

| Frappe Field | Payload Field | Type | Required |
|---|---|---|---|
| purchase_order | purchaseOrder | relationship → PurchaseOrder | ✅ |
| supplier | supplier | relationship → Supplier | ✅ |
| receipt_date | receiptDate | date | ✅ |
| status | status | select | ✅ |
| items (child table) | items | array | ✅ |
| total_qty | totalQty | number (read-only) | ❌ |
| grand_total | grandTotal | number (read-only) | ❌ |

**Purchase Receipt Items (Child Table)**:
| Frappe Field | Payload Field | Type |
|---|---|---|
| purchase_order_item | purchaseOrderItem | text (reference to PO item) |
| item_code | itemCode | relationship → Item |
| qty | qty | number (received qty) |
| rate | rate | number |
| amount | amount | number |
| warehouse | warehouse | relationship → Warehouse |
| stock_uom | stockUom | text |
| quality_inspection | qualityInspection | relationship → QualityInspection |

**do's**:
- Link to Purchase Order so you can only receive what was ordered
- Validate received qty ≤ ordered qty (use `beforeChange` hook)
- Create/link Quality Inspection if `qualityInspection` field is set
- Update Item stock (opening_stock += received_qty) in `afterChange` hook

**don'ts**:
- Don't allow receiving items not on the linked Purchase Order
- Don't allow receiving more than ordered qty
- Don't forget to update stock ledger entries

---

### 4. Purchase Invoice (Bill from Supplier)

**Frappe doctype**: `accounts/doctype/purchase_invoice/purchase_invoice.json`

This records the vendor's bill against received goods.

| Frappe Field | Payload Field | Type | Required |
|---|---|---|---|
| supplier | supplier | relationship → Supplier | ✅ |
| purchase_receipt | purchaseReceipt | relationship → PurchaseReceipt | ❌ |
| bill_date | billDate | date | ✅ |
| due_date | dueDate | date | ✅ |
| status | status | select | ✅ |
| items (child table) | items | array | ✅ |
| taxes (child table) | taxes | array | ❌ |
| grand_total | grandTotal | number (read-only) | ❌ |
| outstanding_amount | outstandingAmount | number (read-only) | ❌ |
| advance_paid | advancePaid | number (read-only) | ❌ |
| paid_amount | paidAmount | number (read-only) | ❌ |
| is_paid | isPaid | checkbox | ❌ |
| mode_of_payment | modeOfPayment | relationship → PaymentMode | ❌ |
| payment_terms | paymentTerms | relationship → PaymentTerms | ❌ |

**Purchase Invoice Items**:
| Frappe Field | Payload Field | Type |
|---|---|---|
| purchase_receipt_item | purchaseReceiptItem | text |
| item_code | itemCode | relationship → Item |
| qty | qty | number |
| rate | rate | number |
| amount | amount | number |

**Purchase Invoice Taxes**: Same structure as Purchase Order taxes.

**do's**:
- Link to Purchase Receipt for auto-populating items
- Auto-calculate `outstandingAmount = grandTotal - paidAmount`
- Use `beforeChange` hook to generate payment schedule from `paymentTerms`
- Lock status: Draft → Submitted → Paid → Returned → Cancelled

**don'ts**:
- Don't allow paying more than outstanding
- Don't skip linking to Purchase Receipt — this breaks audit trail
- Don't allow status regression without proper reason

---

## How Payload CMS Helps

### 1. Auto-Generated Admin Panel
Payload automatically generates a full CRUD admin interface from your collection schema. For Purchase Orders, this gives you:
- List view with sortable columns (supplier, date, total, status)
- Create/Edit modal forms with all field types rendered correctly
- Filter sidebar (status, supplier, date range)
- Document detail view with all fields

You don't need to build this — it's generated from your `CollectionConfig`.

### 2. Access Control
```ts
access: {
  read: adminOrPublishedStatus,     // Admin sees all, others see published
  create: adminOnly,                  // Only admins can create POs
  update: adminOnly,                  // Only admins can modify
  delete: adminOnly,                  // Only admins can delete
}
```
This replaces Frappe's Role-based Permission system (Role → Document Type → Permission Level).

### 3. Hooks (Server Scripts Replacement)
Frappe server scripts (Python) become Payload hooks (TypeScript):
```ts
hooks: {
  beforeChange: [autoCalculateHook],
  afterChange: [createStockEntryHook],
  afterDelete: [releaseReservedStockHook],
}
```
This is cleaner — no Python server files, no `frappe.db.commit()`, no manual transaction管理.

### 4. Versions (Draft/Submit Workflow)
```ts
versions: {
  drafts: { autosave: true },
  maxPerDoc: 50,
}
```
Replaces Frappe's `docstatus` (0=Draft, 1=Submitted, 2=Cancelled) workflow. Use `status` field + versions for the same effect.

### 5. Relationship Fields
```ts
{ name: 'supplier', type: 'relationship', relationTo: 'suppliers' }
```
This replaces Frappe's `Link` field type. Payload populates the relationship dropdown from the target collection.

### 6. Array Fields (Child Tables)
```ts
{ name: 'items', type: 'array', fields: [...] }
```
This replaces Frappe's `Table` field type (child table). Each item in the array is a sub-document.

### 7. TypeScript Safety
All relations are typed via `payload-types.ts` auto-generation. No more runtime TypeError from missing relations.

### 8. Local API + Server Components
```ts
const payload = await getPayload({ configPromise })
const po = await payload.find({ collection: 'purchase-orders', where: { ... } })
```
This replaces Frappe's `frappe.get_list()` with type-safe TypeScript and Next.js server components.

### 9. Real-Time Updates
With Payloads's real-time subscription, you can replace Frappe's Server-Sent Events (SSE) for live status updates on order pages.

---

## shadcn/ui Component Mapping

### Table Views (List Pages)
| Purpose | Component |
|---|---|
| Data table | `Table`, `TableHeader`, `TableBody`, `TableRow`, `TableHead`, `TableCell` |
| Sort column | `TableHead` with click handler |
| Filter row | `TableRow` with `Input`, `Select` in cells |
| Pagination | `Pagination`, `PaginationContent`, `PaginationItem`, `PaginationLink` |
| Page size select | `Select` |
| Status badge | `Badge` (variant based on status) |
| Loading skeleton | `Skeleton` |
| Empty state | `Empty` (custom) or `Card` with `CardContent` |
| Search | `Input` with `Search` icon |
| Breadcrumb | `Breadcrumb`, `BreadcrumbItem`, `BreadcrumbLink` |

### Form Views (Create/Edit)
| Purpose | Component |
|---|---|
| Form wrapper | `Form`, `FormField`, `FormItem`, `FormLabel`, `FormControl`, `FormMessage`, `FormDescription` |
| Text input | `Input` |
| Number input | `Input` type="number" |
| Date picker | `Calendar` + `Popover` (or `react-day-picker`) |
| Select dropdown | `Select`, `SelectTrigger`, `SelectContent`, `SelectItem` |
| Textarea | `Textarea` |
| Checkbox | `Checkbox` |
| Radio group | `RadioGroup`, `RadioGroupItem` |
| Tabs for sections | `Tabs`, `TabsList`, `TabsTrigger`, `TabsContent` |
| Card sections | `Card`, `CardHeader`, `CardTitle`, `CardContent`, `CardFooter` |
| Submit button | `Button` |
| Cancel button | `Button` variant="outline" |
| Delete button | `Button` variant="destructive" |
| Modal confirm | `Dialog`, `DialogContent`, `DialogHeader`, `DialogFooter` |
| Item picker modal | `Dialog` + `Command` (Combobox) |
| Mobile drawer | `Sheet`, `SheetContent`, `SheetHeader` |
| Toast notification | `Toast`, `ToastTitle`, `ToastDescription`, `useToast` |
| Inline alert | `Alert`, `AlertTitle`, `AlertDescription` |
| Loading state | `Spinner` (custom) |
| Collapsible section | `Collapsible`, `CollapsibleTrigger`, `CollapsibleContent` |
| Tooltip | `Tooltip`, `TooltipContent`, `TooltipProvider` |
| Slider (range) | `Slider` |
| Auto-resize textarea | Autosize `Textarea` (custom or `react-textarea-autosize`) |

### Detail Views
| Purpose | Component |
|---|---|
| Header with status | `Card` + `Badge` |
| Info grid | `Grid` layout with `Card` per section |
| Tab layout | `Tabs` for Items, Taxes, Other Info, History |
| Sub-table (items) | `Table` with `TableRow` alternating bg |
| Timeline | Custom vertical timeline or `Timeline` (custom) |
| Print view | `@media print` CSS styles |

---

## Do's and Don'ts Summary

### DO ✅
1. Use `beforeChange` hooks for calculations (totals, taxes, amounts)
2. Use `beforeValidate` hooks for status transition validation
3. Use `afterChange` hooks for side effects (stock updates, notifications)
4. Use `timestamps: true` for all transactional collections
5. Use `versions: { drafts: true }` for document workflow
6. Use `index: true` and `unique: true` on frequently queried fields
7. Use `admin.position: 'sidebar'` for meta fields (date, status, totals)
8. Use `admin.readOnly: true` for calculated fields
9. Use `admin.condition` for conditional fields (show only if variant items enabled)
10. Use `admin.initCollapsed: true` for array fields to reduce initial visual noise
11. Use `select` type for status fields to enforce valid state transitions
12. Type all relationship fields with `relationTo: 'collection-slug'`
13. Keep child table fields in `array` with `minRows` and `admin.initCollapsed`
14. Use `payload-types.ts` for TypeScript type safety (run after schema changes)
15. Use `depth` parameter when querying to populate relationships
16. Use `overrideAccess: false` when operating on behalf of a user in Local API
17. Use `req` in nested operations for transaction atomicity
18. Use `slugField()` for URL-friendly identifiers
19. Add `revalidatePage` hook to Next.js for ISR revalidation
20. Use `filterOptions` on relationship fields to limit selectable documents

### DON'T ❌
1. Don't store calculated values as user-editable (use hooks to compute)
2. Don't allow status regression without proper workflow logic
3. Don't use Frappe's `naming_series` — use Payload auto-id or slug
4. Don't use `any` type for relationship fields — be specific
5. Don't skip `overrideAccess: false` in API routes with user context
6. Don't nest operations without `req` for transaction safety
7. Don't use `payload.find` without `depth` parameter (relationships return IDs only)
8. Don't create new collections without updating `payload.config.ts`
9. Don't modify `payload-types.ts` directly — run `pnpm payload generate:types`
10. Don't use `fetch` from browser for server operations — use Payload Local API
11. Don't store files in DB — use Upload collections for media/documents
12. Don't use `any` as field value type — always be specific
13. Don't skip validation — use `required: true`, `min`, `max`, `minLength`, `maxLength`
14. Don't create infinite loops in hooks — use `req.context` flags
15. Don't use `password` as a field name (reserved) — use `passwordHash` if needed

---

## Implementation Order for Week 1

### Day 1: Suppliers
1. Create `src/collections/Suppliers/index.ts`
2. Add to `payload.config.ts`
3. Create shadcn form components for Supplier
4. Test CRUD in admin panel
5. Run `pnpm payload generate:types`

### Day 2: Purchase Orders
1. Create `src/collections/PurchaseOrders/index.ts`
2. Create `src/collections/PurchaseOrderItems/` (array definition)
3. Create hooks for auto-calculation
4. Create shadcn form components for PO (tabs: Items, Taxes, Summary)
5. Add PO list page with table + filters
6. Test status transitions

### Day 3: Purchase Receipts
1. Create `src/collections/PurchaseReceipts/index.ts`
2. Link to Purchase Order (validate qty)
3. Create hooks for stock update on receive
4. Build receipt form + list
5. Test receiving goods against PO

### Day 4: Purchase Invoices
1. Create `src/collections/PurchaseInvoices/index.ts`
2. Link to Purchase Receipt
3. Tax calculation in beforeChange hook
4. Outstanding amount logic
5. Build invoice form + list
6. Test payment marking

### Day 5: Integration & Polish
1. Wire Supplier → PO → Receipt → Invoice flow
2. Add shadcn dashboard widget for purchase summary
3. Create print template (Next.js page)
4. Add access control for different roles
5. Write seed data script for testing
6. Generate types and verify TypeScript

---

## Payment Terms Template (Supporting Collection)

| Frappe Field | Payload Field |
|---|---|
| template_name | name (text) |
| terms | terms (array of: invoice_portion, due_days, description) |

```ts
{
  name: 'paymentTerms',
  type: 'relationship',
  relationTo: 'payment-terms',
}
```

## Tax Template (Supporting Collection)

| Frappe Field | Payload Field |
|---|---|
| title | name (text) |
| taxes (child table) | taxes (array: account_head, rate, description, add_deduct) |

This supports the `taxesTemplate` relationship on Purchase Orders and Invoices.

## Seed Data Script (Day 5)

```ts
// scripts/seed-purchase.ts
import { payload } from '@payload-config'
// Create sample Supplier, Items, TaxTemplate, PaymentTerms
// Create sample Purchase Order with items
// Create sample Purchase Receipt
// Create sample Purchase Invoice
```

