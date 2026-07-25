---
name: frappe
description: Use when working with Frappe ERPNext projects (Frappe framework, doctypes, hooks, print formats, workflows). Use when debugging Frappe errors, understanding doctype architecture, porting Frappe to other frameworks, or working with Frappe's Python/JavaScript codebase. Use when analyzing models, controllers, reports, or server scripts in Frappe.
---

# Frappe ERPNext Development

Frappe is a full-stack web framework with an integrated ERP system (ERPNext). It uses Python for the backend and JavaScript/Shell for the frontend.

## Key Architecture

### Doctype (Document Type)
A doctype is Frappe's equivalent of a database model/collection. Each doctype defines:
- **Fields** (schema/columns)
- **Server-side logic** (Python controllers)
- **Client-side logic** (JavaScript)
- **Permissions** (role-based access)
- **Workflows** (state transitions)
- **Print Formats** (report templates)

### Directory Structure
```
frappe/
├── frappe/                    # Core framework
│   ├── model/                 # ORM (Document model)
│   ├── database/              # Database layer (Postgres/MongoDB)
│   ├── utils/                 # Utilities
│   ├── auth.py                # Authentication
│   └── ...
├── erpnext/                   # ERPNext application (doctypes + business logic)
│   ├── accounts/              # Accounting (GL, Journal Entry, Invoice, Payment)
│   ├── buying/                # Procurement (Purchase Order, Supplier)
│   ├── selling/               # Sales (Sales Order, Customer, Quotation)
│   ├── stock/                 # Inventory (Item, Warehouse, Stock Entry)
│   ├── manufacturing/         # BOM, Work Order, Production
│   ├── hr/                    # HR (Employee, Attendance, Leave)
│   ├── projects/              # Projects, Tasks, Timesheet
│   ├── crm/                   # CRM (Lead, Opportunity, Engagement)
│   ├── setup/                 # Setup wizard, Company, defaults
│   └── ...
```

## Essential Doctypes for Porting to Payload CMS

| Frappe Doctype | Purpose | Payload Equivalent |
|---|---|---|
| Item | Product with variants, pricing, UoM | Collection + variant fields |
| Customer | Customer record | User + custom fields |
| Supplier | Vendor record | Collection |
| Sales Order | Customer order | Order collection |
| Purchase Order | Supplier order | Purchase Order collection |
| Quotation | Sales quote | Quote collection |
| Invoice | Bill/invoice | Invoice collection |
| Payment Entry | Payment record | Payment collection |
| Stock Entry | Inventory movement | Stock Movement collection |
| BOM | Bill of Materials | BOM collection |
| Work Order | Manufacturing order | Work Order collection |
| Employee | Employee record | User + custom fields |
| Warehouse | Storage location | Warehouse collection |
| Item Group | Product category | Category collection |
| Delivery Note | Delivery/shipping | Delivery collection |
| Return | Return/refund | Return collection |
| Lead | Sales lead | Lead collection |
| Opportunity | Sales opportunity | Opportunity collection |
| Issue | Support ticket | Ticket collection |
| Task | Task/project task | Task collection |
| Project | Project | Project collection |
| Address | Address record | Address collection |
| Employee Checkin | Attendance | Attendance collection |
| Leave Application | Leave request | Leave collection |
| Company | Company/org | Organization collection |

## Key Frappe Concepts for Porting

### DocType Fields → Payload Collection Fields
```python
# Frappe doctype (JSON)
{
  "fieldname": "item_name",
  "fieldtype": "Data",
  "label": "Item Name",
  "reqd": 1
}
```
```ts
// Payload collection field
{ name: 'itemName', type: 'text', required: true, label: 'Item Name' }
```

### Child Table → Payload Array/Blocks
```python
# Frappe child table (Sales Order Item)
{
  "fieldname": "items",
  "fieldtype": "Table",
  "options": "Sales Order Item"
}
```
```ts
// Payload array field
{
  name: 'items',
  type: 'array',
  fields: [
    { name: 'product', type: 'relationship', relationTo: 'products' },
    { name: 'quantity', type: 'number' },
    { name: 'rate', type: 'number' },
  ]
}
```

### Server Script → Payload Hook
```python
# Frappe server script (Python)
def validate(self):
    if self.status == 'Completed':
        self.completed_on = frappe.utils.nowdate()
```
```ts
// Payload hook (TypeScript)
hooks: {
  beforeChange: [
    async ({ data, operation }) => {
      if (operation === 'create' && data.status === 'completed') {
        data.completedOn = new Date()
      }
      return data
    },
  ],
}
```

### Workflow → Status Field + Hook
```python
# Frappe workflow transitions
{
  "from_status": "Draft",
  "to_status": "Submitted",
  "transition": "Submit"
}
```
```ts
// Payload: use a status select field + hook for transitions
{ name: 'status', type: 'select', options: ['draft', 'submitted', 'cancelled', 'completed'] }

// Hook for state transition logic
hooks: {
  beforeChange: [
    async ({ data, operation, req }) => {
      // Enforce workflow transitions
      const validTransitions = {
        draft: ['submitted'],
        submitted: ['cancelled', 'completed'],
      }
      // ... validation logic
    },
  ],
}
```

### Print Format → Custom Next.js Page
Frappe Print Formats (HTML/Python/Jinja) become Next.js page templates:
```tsx
// app/(app)/orders/[id]/print/page.tsx
export default async function PrintOrder({ params }) {
  const payload = await getPayload({ config })
  const order = await payload.findByID({ collection: 'orders', id: params.id, depth: 2 })
  return <div className="print-page">{/* Print layout */}</div>
}
```

### Roles & Permissions → Access Control
```python
# Frappe role-based permissions
{
  "role": "Sales User",
  "permlevel": 0,
  "read": 1,
  "create": 1,
  "submit": 1,
  "cancel": 0
}
```
```ts
// Payload access control
access: {
  read: ({ req }) => {
    const user = req.user as User
    return user?.roles?.includes('sales') || user?.roles?.includes('admin') || false
  },
  create: ({ req }) => {
    const user = req.user as User
    return user?.roles?.includes('sales') || user?.roles?.includes('admin') || false
  },
}
```

### API Endpoints → Custom Endpoint
```python
# Frappe whitelisted API
@frappe.whitelist()
def get_customers():
    return frappe.get_all("Customer", fields=["name", "email", "customer_name"])
```
```ts
// Payload custom endpoint
export const getCustomers: Endpoint = {
  path: '/customers',
  method: 'get',
  handler: async (req) => {
    const customers = await req.payload.find({ collection: 'customers', limit: 100 })
    return Response.json(customers)
  },
}
```

## Common Frappe Patterns for Porting

### 1. Item with Variants (Product Variants)
Frappe uses `Item Variant` doctype with `variant_based_on` (Item Attribute), while Payload uses `variantOptions` + `variants` fields.

### 2. Auto-Naming (Naming Series)
Frappe naming series (`SO-YYYY-.####`) → Payload auto-increment or custom slug generation in hooks.

### 3. Approval Workflow
Frappe approval → Payload hook + status field + versioning.

### 4. Stock Ledger
Frappe Stock Ledger → Payload with beforeChange/afterChange hooks tracking inventory changes.

### 5. GL Entry (Accounting)
Frappe double-entry accounting → Payload collection with accounts field + hook for balance validation.

## Reference Docs
- Payload CMS Docs: https://payloadcms.com/docs
- Frappe Framework Docs: https://frappeframework.com/docs
- ERPNext Docs: https://erpnext.com/docs
- Frappe GitHub: https://github.com/frappe/frappe
- ERPNext GitHub: https://github.com/frappe/erpnext