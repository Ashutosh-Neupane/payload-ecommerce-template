# Payload CMS Learning Plan — Frappe ERPNext Porting

## Phase 0: What Payload CMS Is

Payload CMS is a **Next.js-native, TypeScript-first headless CMS** that gives you:
- A built-in **admin panel** (auto-generated from your collections)
- A **REST & GraphQL API** for every collection
- **Database adapters** for Postgres, MongoDB, SQLite, and more
- **Field types** (text, select, relationship, upload, rich text, array, blocks, etc.)
- **Hooks** (beforeValidate, beforeChange, afterChange, beforeDelete, afterDelete)
- **Access control** (collection-level, document-level, field-level)
- **Authentication** (built-in with JWT, email verification, etc.)
- **Plugin system** (ecommerce, SEO, forms, storage, etc.)

### Key Difference from Frappe
| Frappe ERPNext | Payload CMS |
|---|---|
| Python + MariaDB/Postgres | TypeScript + Postgres/MongoDB |
| Server-side rendering | Next.js (SSR/SSG/ISR) |
| Frappe ORM + DocType | Payload collections + Postgres adapter |
| built-in admin UI | Auto-generated admin from schema |
| doctype fields | collection fields |
| Server Script | Hooks (beforeChange, afterChange) |
| Roles & Permissions | Access Control (Read/Create/Update/Delete) |
| API endpoints | Collection REST/GraphQL + custom endpoints |
| Print Formats | Custom Next.js pages |

---

## Phase 1: Core Concepts (Days 1–3)

### 1.1 Collections — Your Database Tables

Every collection is a **document type** (like a Frappe doctype). Defined in `src/collections/`.

**Minimal collection:**
```ts
// src/collections/Products/index.ts
import type { CollectionConfig } from 'payload'

export const Products: CollectionConfig = {
  slug: 'products',           // URL path and internal reference
  admin: {
    useAsTitle: 'title',      // What shows in the sidebar
    defaultColumns: ['title', 'status', 'createdAt'],
  },
  fields: [
    { name: 'title', type: 'text', required: true },
    { name: 'slug', type: 'text', unique: true, index: true },
    { name: 'description', type: 'richText' },
    { name: 'price', type: 'number' },
    { name: 'inStock', type: 'checkbox', defaultValue: true },
  ],
  timestamps: true,            // Adds createdAt, updatedAt
}
```

**Register in config:**
```ts
// payload.config.ts
import { Products } from '@/collections/Products'
import { Pages } from '@/collections/Pages'
import { Media } from '@/collections/Media'
import { Categories } from '@/collections/Categories'
import { Users } from '@/collections/Users'

export default buildConfig({
  collections: [Users, Pages, Categories, Media, Products],
  // ...
})
```

### 1.2 Field Types (The Payload Equivalent of Frappe Fields)

| Frappe Field Type | Payload Field Type | Notes |
|---|---|---|
| Data (text) | `type: 'text'` | |
| Select | `type: 'select', options: [...]` | |
| Link (relationship) | `type: 'relationship', relationTo: 'collection'` | |
| Attach Image | `type: 'upload', relationTo: 'media'` | |
| Text Editor (Rich) | `type: 'richText', editor: lexicalEditor()` | |
| Table (Array) | `type: 'array'` | Repeating rows |
| Section/Block | `type: 'blocks'` | Flexible content |
| Number | `type: 'number'` | |
| Checkbox | `type: 'checkbox'` | |
| Date | `type: 'date'` | |
| Code | `type: 'code'` | |
| Group | `type: 'group'` | Nested object |
| Tabs | `type: 'tabs'` | Organize fields in admin |
| Collapsible | `type: 'collapsible'` | |
| UI Field (custom) | `type: 'ui'` | |

### 1.3 Relationships

**One-to-many** (Product has one Category):
```ts
{
  name: 'category',
  type: 'relationship',
  relationTo: 'categories',
}
```

**Many-to-many** (Product belongs to many Categories):
```ts
{
  name: 'categories',
  type: 'relationship',
  relationTo: 'categories',
  hasMany: true,
}
```

### 1.4 Upload Collection (Media)

```ts
// src/collections/Media/index.ts
import type { CollectionConfig } from 'payload'

export const Media: CollectionConfig = {
  slug: 'media',
  admin: { useAsTitle: 'filename' },
  upload: true,           // ← This makes it an upload collection
  fields: [
    { name: 'alt', type: 'text', label: 'Alt Text' },
  ],
}
```

---

## Phase 2: Hooks & Access Control (Days 4–5)

### 2.1 Hooks (Server Scripts in Frappe)

```ts
// src/collections/Orders/index.ts
export const Orders: CollectionConfig = {
  slug: 'orders',
  hooks: {
    // Runs before saving a document (create or update)
    beforeChange: [
      async ({ data, operation, req }) => {
        if (operation === 'create') {
          // Calculate total from line items
          data.total = data.items.reduce((sum, item) => sum + item.price, 0)
        }
        return data
      },
    ],
    // Runs after saving (with full doc)
    afterChange: [
      async ({ doc, req }) => {
        // Send notification, update inventory, etc.
        await req.payload.create({
          collection: 'activity-log',
          data: { orderId: doc.id, action: 'order_created' },
          req, // ← Required for transaction safety
        })
      },
    ],
    // Runs before deleting
    beforeDelete: [
      async ({ doc, req }) => {
        // Prevent deletion if order has payments
        if (doc.paymentStatus === 'paid') {
          throw new Error('Cannot delete paid orders')
        }
      },
    ],
  },
}
```

### 2.2 Access Control (Roles & Permissions)

```ts
import type { Access } from 'payload'
import type { User } from '@/payload-types'

// Admin only
export const adminOnly: Access = ({ req }) => {
  const user = req.user as User | null
  return user?.roles?.includes('admin') || false
}

// Owner or admin
export const isOwnerOrAdmin: Access = ({ req, doc }) => {
  const user = req.user as User | null
  if (!user) return false
  if (user.roles?.includes('admin')) return true
  return docCustomerID === user.id
}
```

Apply to collection:
```ts
export const Orders: CollectionConfig = {
  slug: 'orders',
  access: {
    read: isOwnerOrAdmin,
    create: adminOnly,
    update: isOwnerOrAdmin,
    delete: adminOnly,
  },
  // ...
}
```

---

## Phase 3: Ecommerce (Day 6–7)

### 3.1 The ecommercePlugin

The project already has `@payloadcms/plugin-ecommerce` installed. It provides:
- **Products** collection (with variants, pricing, inventory)
- **Cart** (stored in localStorage + server sync)
- **Orders** collection
- **Customers** (linked to users)
- **Stripe payments** integration
- **Checkout page** and **order tracking**

**Current setup** (see `src/plugins/index.ts`):
```ts
ecommercePlugin({
  payments: {
    paymentMethods: [
      stripeAdapter({ secretKey, publishableKey, webhookSecret }),
    ],
  },
  products: {
    productsCollectionOverride: ProductsCollection,
  },
  orders: {
    ordersCollectionOverride: ({ defaultCollection }) => ({
      ...defaultCollection,
      fields: [/* custom fields */],
    }),
  },
  customers: {
    slug: 'users',  // Reuse the Users collection as customers
  },
})
```

### 3.2 Product Variants (Frappe Item Variants)

Frappe has "Item Variants" — Payload's ecommerce plugin supports variants via the `variantOptions` and `variants` fields on the Products collection.

---

## Phase 4: Porting Frappe ERPNext Features (Day 8+)

### 4.1 Mapping Frappe Doctypes → Payload Collections

| Frappe Doctype | Payload Collection | Notes |
|---|---|---|
| Customer | `users` (reuse Customers = Users) | Add fields in Users collection |
| Supplier | `suppliers` (new) | Similar to Customers |
| Item | `products` (reuse ecommerce) | Add missing ERPNext fields |
| Item Variant | `variantOptions` (new) | Already referenced by Products |
| Warehouse | `warehouses` (new) | Stock locations |
| Stock Entry | `stock-entries` (new) | In/out of warehouse |
| Sales Order | `sales-orders` (new) | Or use ecommerce orders |
| Purchase Order | `purchase-orders` (new) | |
| Quotation | `quotations` (new) | |
| Invoice | `invoices` (new) | Or use ecommerce orders |
| Payment Entry | `payments` (new) | |
| Accounting Entry | `accounting-entries` (new) | GL entries |
| BOM (Bill of Materials) | `boms` (new) | Manufacturing |
| Employee | `employees` (new) or extend Users | |
| Employee Checkin | `attendance` (new) | |
| Leave Application | `leave-requests` (new) | |
| Issue | `tickets` (new) | Support |
| Task | `tasks` (new) | Project management |
| Project | `projects` (new) | |
| Address | `addresses` (new) | Or use a sub-field |
| Communication | `communications` (new) | |
| Lead | `leads` (new) | CRM |
| Opportunity | `opportunities` (new) | |

### 4.2 Example: Creating a Supplier Collection

```ts
// src/collections/Suppliers/index.ts
import type { CollectionConfig } from 'payload'
import { slugField } from 'payload'

export const Suppliers: CollectionConfig = {
  slug: 'suppliers',
  admin: {
    useAsTitle: 'companyName',
    defaultColumns: ['companyName', 'email', 'phone', 'status', 'createdAt'],
    group: 'ERP',
  },
  fields: [
    { name: 'companyName', type: 'text', required: true },
    { name: 'email', type: 'email', required: true },
    { name: 'phone', type: 'text' },
    { name: 'address', type: 'group', fields: [
      { name: 'line1', type: 'text' },
      { name: 'city', type: 'text' },
      { name: 'country', type: 'text' },
    ]},
    { name: 'taxId', type: 'text', unique: true },
    { name: 'status', type: 'select', options: ['active', 'inactive', 'blacklisted'] },
    { name: 'notes', type: 'textarea' },
    slugField(),
  ],
  timestamps: true,
  access: {
    read: adminOnly,
    create: adminOnly,
    update: adminOnly,
    delete: adminOnly,
  },
}
```

### 4.3 Example: BOM (Bill of Materials)

```ts
// src/collections/BOMs/index.ts
export const BOMs: CollectionConfig = {
  slug: 'boms',
  fields: [
    { name: 'item', type: 'relationship', relationTo: 'products', required: true },
    { name: 'revision', type: 'text', defaultValue: 'A' },
    {
      name: 'items',
      type: 'array',    // ← Like Frappe's child table
      fields: [
        { name: 'item', type: 'relationship', relationTo: 'products', required: true },
        { name: 'quantity', type: 'number', required: true },
        { name: 'unitCost', type: 'number' },
        { name: 'bomLevel', type: 'number', defaultValue: 0 },
      ],
    },
  ],
}
```

---

## Phase 5: Custom Pages & API Routes (Day 10+)

### 5.1 Custom API Endpoints (Like Frappe Server Scripts)

```ts
// src/collections/Orders/endpoints/create-from-cart.ts
import type { Endpoint } from 'payload'
import { stripeAdapter } from '@payloadcms/plugin-ecommerce/payments/stripe'

export const createOrderFromCart: Endpoint = {
  path: '/create-order',
  method: 'post',
  handler: async (req) => {
    const { cart, user } = req
    if (!user) return Response.json({ error: 'Unauthorized' }, { status: 401 })
    if (!cart?.items?.length) return Response.json({ error: 'Cart empty' }, { status: 400 })

    // Create order from cart items
    const order = await req.payload.create({
      collection: 'orders',
      data: {
        user: user.id,
        items: cart.items.map(item => ({
          product: item.product,
          variant: item.variant,
          quantity: item.quantity,
          price: item.price,
        })),
        total: cart.total,
        status: 'pending',
      },
      req,
    })

    return Response.json({ order })
  },
}
```

### 5.2 Custom Frontend Pages (Like Frappe Templates)

Frappe templates (`.html` + Jinja) become **Next.js pages**:

```tsx
// app/(app)/orders/[id]/page.tsx
import { getPayload } from 'payload'
import config from '@payload-config'

export default async function OrderPage({ params }) {
  const payload = await getPayload({ config })
  const order = await payload.findByID({
    collection: 'orders',
    id: params.id,
    depth: 2,  // Populate relationships
  })

  return (
    <div>
      <h1>Order #{order.id}</h1>
      <p>Status: {order.status}</p>
      {order.items.map(item => (
        <div key={item.id}>
          {item.product.title} × {item.quantity} = ${item.price}
        </div>
      ))}
    </div>
  )
}
```

---

## Phase 6: Key Differences to Remember

### Frappe vs Payload Mental Model

- **Frappe DocType** = Payload Collection
- **Frappe Document** = Payload Document (doc)
- **Frappe REST API** = Payload Local/REST/GraphQL API
- **Frappe Server Script** = Payload Hook (beforeChange, afterChange)
- **Frappe Custom Field** = Payload field definition in a collection
- **Frappe Role/Permission** = Payload Access Control
- **Frappe Print Format** = Custom Next.js page template
- **Frappe Workflow** = Hooks + status fields
- **Frappe Scheduled Job** = Next.js cron / background job
- **Frappe Email** = Payload Email adapter (nodemailer, resend, etc.)
- **Frappe File Upload** = Payload Upload collection (media)

---

## Suggested Learning Order

1. **Day 1**: Read SKILL.md, create a simple collection, explore admin panel
2. **Day 2**: Learn all field types, add relationships between collections
3. **Day 3**: Write hooks (beforeChange, afterChange), practice access control
4. **Day 4**: Write custom endpoints, query the API with `depth`, `select`, `where`
5. **Day 5**: Set up Stripe payments, test the cart/checkout workflow
6. **Day 6**: Build the Suppliers collection (new ERP feature)
7. **Day 7**: Build the BOM collection (new ERP feature)
8. **Day 8**: Add Orders with custom status workflow
9. **Day 9**: Add Inventory/Warehouse tracking
10. **Day 10**: Build custom frontend pages for the ERP features

