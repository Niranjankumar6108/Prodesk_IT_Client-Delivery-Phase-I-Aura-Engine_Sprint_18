# Aura Engine — Inventory Intelligence Dashboard

**ProDesk IT · Sprint 18 · Client Delivery Phase I**

Aura Engine is a full-stack inventory management dashboard. It provides a React dashboard for reviewing product stock, searching and filtering a catalog, viewing inventory analytics, and exporting filtered inventory to CSV. The Express API stores product records in MongoDB and provides product-management and analytics endpoints.

> This documentation describes the source code in this repository. It does not claim that the application has been deployed, load-tested, or configured with a production database.

## Features

### Inventory dashboard
- KPI cards for total SKUs, inventory valuation, and out-of-stock items.
- Inventory table with product name, SKU, category, price, cost, stock quantity, reorder level, and last-updated date.
- Search by product name, SKU, or category, using a 500 ms debounce.
- Category, maximum-stock, and price-range filters.
- Sortable product, SKU, category, price, cost, stock, and last-updated columns.
- Server-side pagination.
- CSV export of all records matching the active filters.

### Analytics
- Total SKU count.
- Total inventory valuation, calculated as selling price multiplied by stock quantity.
- Out-of-stock item count.
- Ten lowest-stock products for restock attention.
- Category valuation and SKU-count breakdown.
- Bar and pie charts rendered with Recharts.

### Backend API
- Express REST API with MongoDB/Mongoose persistence.
- Product create, list, update, and delete endpoints.
- Product request validation using Zod.
- Search, category, stock, price, pagination, and sorting query support.
- Centralized not-found and error middleware.
- Helmet security headers, configurable CORS, Morgan request logging, and API rate limiting.
- Health endpoint.
- Seed script that generates 50,000 synthetic inventory products in batches.

## Technology stack

| Area | Technologies |
|---|---|
| Frontend | React 18, Vite 6, JavaScript |
| UI and charts | Lucide React, Recharts |
| Backend | Node.js, Express 4 |
| Database | MongoDB, Mongoose 8 |
| Validation | Zod |
| Security and middleware | Helmet, CORS, express-rate-limit |
| Logging | Morgan |
| Sample data | Faker.js |
| Development | npm, Nodemon |

## Project structure

```text
Prodesk_IT_Client-Delivery-Phase-I-Aura-Engine_Sprint_18-main/
├── backend/
│   ├── scripts/
│   │   └── seed.js
│   ├── src/
│   │   ├── config/
│   │   │   └── database.js
│   │   ├── controllers/
│   │   │   ├── analyticsController.js
│   │   │   └── inventoryController.js
│   │   ├── middleware/
│   │   │   ├── errorMiddleware.js
│   │   │   └── validateProduct.js
│   │   ├── models/
│   │   │   └── Product.js
│   │   ├── routes/
│   │   │   ├── analyticsRoutes.js
│   │   │   └── inventoryRoutes.js
│   │   └── utils/
│   │       └── asyncHandler.js
│   ├── .env.example
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Analytics.jsx
│   │   │   ├── InventoryTable.jsx
│   │   │   └── KpiCard.jsx
│   │   ├── hooks/
│   │   │   └── useDebouncedValue.js
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── styles.css
│   ├── .env.example
│   ├── package.json
│   └── vite.config.js
├── .gitignore
├── Prompts.md
└── README.md
```

## Prerequisites

- Node.js (LTS recommended) and npm
- MongoDB local server or MongoDB Atlas database
- Git (for version control)

## Run locally on Windows PowerShell

### 1. Backend setup

Open PowerShell in the repository root:

```powershell
cd backend
npm install
Copy-Item .env.example .env
```

Open `backend/.env` and configure the values:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://127.0.0.1:27017/aura_engine
CORS_ORIGIN=http://localhost:5173
```

For MongoDB Atlas, replace `MONGODB_URI` with your own Atlas connection string. Do not commit `.env` or share database credentials.

Start the backend:

```powershell
npm run dev
```

The API normally runs at `http://localhost:5000`.

Available backend scripts:

| Command | Purpose |
|---|---|
| `npm run dev` | Start Express with Nodemon |
| `npm start` | Start Express with Node |
| `npm run seed` | Replace the products collection with generated sample data |

### 2. Optional: seed synthetic inventory data

Only use a dedicated development/test database. The seed script deletes all existing documents from the `products` collection before inserting 50,000 synthetic products in batches.

From the `backend` directory:

```powershell
npm run seed
```

Do not run this command against a production database or any database containing data you need to keep.

### 3. Frontend setup

Open a second PowerShell terminal from the repository root:

```powershell
cd frontend
npm install
Copy-Item .env.example .env
```

Set `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

Start Vite:

```powershell
npm run dev
```

Open the local URL printed by Vite, normally `http://localhost:5173`.

Available frontend scripts:

| Command | Purpose |
|---|---|
| `npm run dev` | Start Vite development server |
| `npm run build` | Create the production build in `dist/` |
| `npm run preview` | Preview the production build locally |

## Environment variables

### Backend (`backend/.env`)

| Variable | Required | Description |
|---|---:|---|
| `PORT` | No | Express port; defaults to `5000` |
| `NODE_ENV` | No | Runtime environment; affects request-log format |
| `MONGODB_URI` | Yes | MongoDB connection string |
| `CORS_ORIGIN` | No | Comma-separated allowed origin(s); defaults to `http://localhost:5173` |

### Frontend (`frontend/.env`)

| Variable | Required | Description |
|---|---:|---|
| `VITE_API_URL` | No | API base URL; defaults to `http://localhost:5000/api` |

Vite variables prefixed with `VITE_` are included in browser-side code. Never put database passwords, private keys, or other secrets in frontend environment variables.

## API reference

Base URL:

```text
http://localhost:5000/api
```

### Health

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Returns API status, environment, and timestamp |

### Inventory

| Method | Endpoint | Description |
|---|---|---|
| GET | `/inventory` | List products with filters, sorting, and pagination |
| GET | `/inventory/categories` | Return distinct product categories |
| POST | `/inventory` | Create a product |
| PUT | `/inventory/:id` | Update a product |
| DELETE | `/inventory/:id` | Delete a product |

### Analytics

| Method | Endpoint | Description |
|---|---|---|
| GET | `/analytics` | Return inventory summary, restock priorities, and category valuation |

### Inventory query parameters

`GET /api/inventory` supports:

| Parameter | Description |
|---|---|
| `page` | Page number; default `1` |
| `limit` | Page size; default `50`, maximum `1000` |
| `sort` | Sort field; prefix with `-` for descending order |
| `search` | MongoDB text search across product name, SKU, and category |
| `category` | Exact category match |
| `maxStock` | Maximum stock quantity |
| `minPrice` | Minimum selling price |
| `maxPrice` | Maximum selling price |

Allowed sort fields: `productName`, `sku`, `category`, `price`, `cost`, `stockQuantity`, `reorderLevel`, and `lastUpdated`.

Example:

```http
GET /api/inventory?page=1&limit=25&search=headphones&category=Electronics&minPrice=10&maxPrice=500&sort=-lastUpdated
```

### Create product example

```http
POST /api/inventory
Content-Type: application/json
```

```json
{
  "productName": "Wireless Headphones",
  "sku": "AUR-000001",
  "category": "Electronics",
  "price": 129.99,
  "cost": 75.00,
  "stockQuantity": 40,
  "reorderLevel": 10
}
```

The create validator requires all seven fields. Product name and category are trimmed; SKU is normalized to uppercase by the Mongoose model. Price and cost must be non-negative, stock and reorder level must be non-negative integers, and price cannot be lower than cost.

### Update product example

```http
PUT /api/inventory/PRODUCT_OBJECT_ID
Content-Type: application/json
```

```json
{
  "stockQuantity": 55,
  "reorderLevel": 12
}
```

The update endpoint accepts a partial product body. The backend checks that the product ID is a valid MongoDB ObjectId and that the product exists.

### Response shape

Successful endpoints use a JSON object with `success: true`. Inventory listing returns `data` and a `pagination` object. Validation failures return `success: false`, a message, and field-level `errors`.

## Data model

The `Product` Mongoose model includes:

| Field | Type / rule |
|---|---|
| `productName` | Required trimmed string, max 180 characters |
| `sku` | Required unique uppercase string |
| `category` | Required trimmed string, indexed |
| `price` | Required non-negative number |
| `cost` | Required non-negative number |
| `stockQuantity` | Required non-negative integer |
| `reorderLevel` | Required non-negative integer |
| `lastUpdated` | Date, defaults to current time |
| `createdAt`, `updatedAt` | Mongoose timestamps |

Indexes support unique SKU lookups, category/product-name lookups, and text search over product name, SKU, and category.

## Security and delivery considerations

- `.env` files and credentials must remain outside Git.
- Restrict MongoDB Atlas network access and use a least-privilege database user.
- Configure `CORS_ORIGIN` to trusted frontend origins in production.
- The current API does **not** implement user authentication or role-based authorization. Do not expose write endpoints to an untrusted public environment without adding suitable access controls.
- The seed script is destructive to the configured `products` collection.
- The configured API-wide rate limit is 600 requests per 15-minute window.
- Validate production settings and test error handling before client delivery.

## Verification checklist

- [ ] MongoDB connects successfully.
- [ ] `GET /api/health` returns `success: true`.
- [ ] `GET /api/inventory` returns a paginated response.
- [ ] Categories load in the frontend filter.
- [ ] Search and category/stock/price filters work.
- [ ] Sorting and pagination work.
- [ ] Analytics KPI values and charts load.
- [ ] CSV export downloads records matching active filters.
- [ ] Product create/update/delete endpoints are tested in a safe database.
- [ ] Invalid product data returns validation errors.
- [ ] Frontend production build completes with `npm run build`.

## Author

**Niranjan Kumar**  
ProDesk IT · Sprint 18 · Aura Engine

---

*This documentation is based on the supplied Sprint 18 source archive. Deployment status, production security, live database behavior, and performance benchmarks require separate verification.*
