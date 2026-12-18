# Aura Engine — Sprint 18 Prompt Documentation

**Project:** Aura Engine — Inventory Intelligence Dashboard  
**Program:** ProDesk IT · Sprint 18 · Client Delivery Phase I  
**Documentation owner:** Niranjan Kumar

This document contains reusable prompts for working on the Aura Engine repository. The prompts are intended to guide future development and review; they are not a transcript or claim to list every prompt historically used.

## 1. Project context

```text
I am working on Aura Engine, a full-stack inventory management dashboard.
The frontend uses React 18, Vite, Recharts, and Lucide React. The backend
uses Node.js, Express, MongoDB, and Mongoose. Zod validates product
requests. The app supports product inventory CRUD, server-side search,
filtering, sorting, pagination, dashboard analytics, and CSV export.
A backend seed script generates 50,000 synthetic product records.

Before changing anything, inspect the existing source files and preserve
the current architecture and API contracts. Give beginner-friendly
instructions with exact file paths and Windows PowerShell commands.
```

## 2. Understand the repository

```text
Review the complete Aura Engine repository.

Inspect the backend package scripts, server setup, database connection,
Product model, inventory and analytics routes/controllers, validation
middleware, error handling, and seed script.

Inspect the React app, analytics and table components, KPI card, debounce
hook, API helper, styles, Vite configuration, and environment examples.

Explain the data flow, folder structure, implemented features, endpoints,
and configuration. Separate verified implementation from assumptions.
Do not invent functionality that is not present in the code.
```

## 3. Inventory CRUD enhancement

```text
Improve the Aura Engine product CRUD functionality.

The Product model contains productName, sku, category, price, cost,
stockQuantity, reorderLevel, lastUpdated, and Mongoose timestamps.
The API routes are mounted under /api/inventory:
GET /, GET /categories, POST /, PUT /:id, DELETE /:id.

Inspect the existing Zod validation and controller behavior first.
Preserve current response shapes and validation rules. Check duplicate
SKU handling, invalid ObjectIds, missing products, partial updates,
price-versus-cost validation, and database errors.

Provide exact files changed and manual API tests. Do not add authentication
claims unless authentication is actually implemented.
```

## 4. Search, filters, sorting, and pagination

```text
Review the inventory listing endpoint and frontend filter controls.

The API supports page, limit, sort, search, category, maxStock, minPrice,
and maxPrice. Sorting is restricted to an allowlist of product fields.
The frontend uses a 500 ms debounce and server-side pagination.

Check boundary values, invalid numeric parameters, empty search values,
combined filters, stable sorting, page reset behavior, and request
cancellation. Preserve the existing API contract and provide examples
for testing each filter combination.
```

## 5. Analytics accuracy prompt

```text
Review the Aura Engine analytics endpoint and dashboard charts.

The backend returns:
- summary: totalSkus, totalInventoryValue, outOfStockItems
- restockPriority: up to 10 products with the lowest stock quantity
- categoryValuation: stock valuation and SKU count grouped by category

Verify the MongoDB aggregation calculations and empty-database behavior.
Check that the React KPI cards, bar chart, and pie chart use the returned
fields correctly. Identify any metric ambiguity, such as valuation being
based on selling price multiplied by stock quantity. Do not invent
metrics or claim analytics accuracy without validating the data.
```

## 6. CSV export prompt

```text
Review the CSV export in the Aura Engine frontend.

The export should retrieve all pages matching the currently active
filters, preserve the expected columns, escape embedded quotes, include
a UTF-8 BOM, and download a dated CSV file.

Check large-result behavior, request failures, memory usage, filename
safety, and whether the exported rows match the table filters. Suggest
a streaming/server-side alternative only if it is justified by the
expected data volume. Include a reproducible manual test.
```

## 7. Seed data safety prompt

```text
Review backend/scripts/seed.js.

The script connects to MONGODB_URI, deletes all documents from the
Product collection, creates indexes, and inserts 50,000 synthetic
products in batches of 1,000 using Faker.js.

Assess data-loss risks and improve safety. Consider requiring an explicit
confirmation or a dedicated seed-mode environment flag, clearly warning
which database is targeted, and making the operation difficult to run
against production. Preserve deterministic SKU uniqueness and report
batch progress. Explain every destructive behavior before proposing
changes.
```

## 8. Backend validation and error handling

```text
Perform a focused review of the Aura Engine Express backend.

Inspect Zod request validation, numeric query parsing, sort-field
allowlisting, ObjectId validation, async error handling, not-found
responses, MongoDB errors, Helmet, CORS, Morgan, and express-rate-limit.

Identify concrete risks with file paths and severity. Verify that request
validation rejects unexpected fields and invalid values. Recommend
specific fixes without replacing working code unnecessarily.
```

## 9. Security and client delivery review

```text
Perform a security-readiness review of Aura Engine before client delivery.

Inspect environment variable handling, .gitignore, database access,
CORS origins, rate limiting, request body limits, error responses,
logging, and all write endpoints.

Important: determine from the actual code whether authentication and
authorization exist. If they are absent, clearly state that write routes
are not protected by user identity and recommend an appropriate
authentication/authorization design before public production exposure.

Do not claim the application is production-secure just because Helmet
or rate limiting is configured. Never expose credentials in logs or
documentation.
```

## 10. Frontend UI and accessibility prompt

```text
Improve the Aura Engine dashboard while preserving its existing
inventory workflow and visual identity.

Review the sidebar, command-center header, KPI cards, analytics charts,
filter toolbar, sortable inventory table, pagination, loading state,
empty state, error banner, and CSV export control.

Improve responsive behavior, keyboard access, semantic labels, focus
visibility, chart readability, and loading/error feedback. Avoid
unnecessary dependencies. Provide exact file paths and verification
steps for desktop and mobile widths.
```

## 11. Performance review prompt

```text
Review Aura Engine performance for a large inventory collection.

Focus on MongoDB indexes, text search, countDocuments, aggregation
pipelines, stable sort behavior, pagination limits, lean queries,
frontend request cancellation, debounced search, chart rendering,
and CSV export across all pages.

Identify likely bottlenecks from code inspection. Recommend benchmarks
and test data sizes. Do not state that the application supports a
specific throughput or latency until it has been measured.
```

## 12. Debugging prompt

```text
Help me diagnose this Aura Engine issue.

Error message:
[PASTE THE COMPLETE ERROR]

Expected behavior:
[DESCRIBE WHAT SHOULD HAPPEN]

Actual behavior:
[DESCRIBE WHAT HAPPENS]

Relevant file, endpoint, or command:
[PASTE FILE PATH / API URL / COMMAND]

Inspect the supplied code and logs, identify the likely root cause,
and provide the smallest safe fix. Include complete replacement code
only when necessary. Give exact Windows PowerShell commands and
specific steps to verify the fix. Do not ask me to share .env secrets.
```

## 13. API documentation prompt

```text
Generate API documentation from the actual Aura Engine route,
controller, model, and validation files.

Document the health, inventory, categories, CRUD, and analytics routes.
For each route include method, path, query parameters or request body,
success response structure, and validation/not-found error behavior.

Use only verified field names and response shapes. Clearly identify
that authentication is not currently implemented if that remains true.
Include curl or Postman examples without real database credentials.
```

## 14. Testing plan prompt

```text
Create a manual test plan for Aura Engine Sprint 18.

Cover:
- API health and MongoDB connection
- product create, list, update, and delete
- duplicate SKU and invalid product payloads
- invalid and missing product IDs
- search, category, stock, and price filters
- sort allowlist and sort direction
- pagination boundaries and empty results
- analytics on populated and empty collections
- frontend KPI and chart rendering
- CSV export with active filters and multiple pages
- backend and frontend production builds

For every test provide preconditions, exact steps, expected result,
and whether MongoDB or seed data is required. Do not mark a test as
passed unless test evidence is supplied.
```

## 15. Deployment preparation prompt

```text
Prepare Aura Engine for deployment using the existing source code.

The backend reads PORT, NODE_ENV, MONGODB_URI, and CORS_ORIGIN.
The frontend reads VITE_API_URL. The backend exposes GET /api/health.
The frontend has npm run build and the backend has npm start.

Provide separate frontend, backend, and MongoDB configuration steps.
Explain production CORS configuration, environment variables, secret
handling, build/start commands, health checks, and post-deployment
smoke tests. Do not invent deployment URLs or claim deployment has
succeeded without checking the live services.
```

## 16. README update prompt

```text
Update README.md for Aura Engine using only the current repository.

Verify the package scripts, dependencies, folder structure, model fields,
routes, query parameters, validation rules, environment variables,
seed behavior, and frontend features.

Include Windows PowerShell setup, API examples, a warning that the seed
script deletes the existing products collection, and the current
authentication/authorization limitations. Do not invent features,
deployment links, test results, or performance claims.
```

## 17. Change request template

```text
Feature or issue:
[Describe the requested change]

Expected behavior:
[Describe the desired result]

Current behavior:
[Describe the current result]

Relevant files or error:
[Paste file paths, logs, API response, or screenshots]

Constraints:
- Preserve existing working features.
- Keep frontend and backend API contracts consistent.
- Do not expose environment secrets.
- Explain destructive database operations before suggesting them.
- Provide exact Windows PowerShell commands.
- Include a practical verification checklist.
```

## Working rules

1. Inspect existing source files before making changes.
2. Preserve current working features and API response contracts.
3. Avoid unnecessary dependencies and unrelated rewrites.
4. Keep credentials in backend environment variables.
5. Never commit `.env`, database passwords, or API secrets.
6. Do not run the seed script against production or valuable data.
7. Identify missing authentication/authorization honestly.
8. Distinguish code that exists from behavior that has been tested.
9. Provide exact file paths and reproducible test steps.
10. Do not claim deployment, benchmarks, or tests succeeded without evidence.

---

*These prompts are reusable development and review templates based on the supplied Sprint 18 source archive.*
