# StyleCast ERP

A multi-tenant ERP for independent fashion brands selling on the StyleCast marketplace. Brands manage products, variants and stock, take and fulfil orders, set shipping rates, and track sales. A platform admin reviews and approves new brands.

**Live demo: <https://ritik-mewada.github.io/stylecast_erp/>**

The demo runs entirely in your browser on a built-in mock of the API, so nothing you do there is saved. Sign in with one of the demo-account buttons on the login page (any password works) to try each role: brand owner, brand manager, operations manager or platform admin.

![Dashboard](docs/screenshots/dashboard.png)

## Screenshots

| | |
|---|---|
| ![Orders](docs/screenshots/orders.png) **Orders.** Search and filter by status and payment. | ![Order detail](docs/screenshots/order-detail.png) **Order detail.** Only the valid next steps are offered (confirm, ship, deliver, cancel, refund). |
| ![Product editor](docs/screenshots/product-editor.png) **Product editor.** Variants with their own SKU, price override and stock, plus image uploads. | ![Inventory](docs/screenshots/inventory.png) **Inventory.** Inline stock edits, with low and out-of-stock filters. |
| ![Brand approvals](docs/screenshots/admin-approvals.png) **Platform admin.** The brand approval queue. | ![Dashboard in dark mode](docs/screenshots/dashboard-dark.png) **Dark mode.** Follows the system setting or the toggle. |

## Features

- **Multi-tenant:** every brand sees only its own products, stock, orders and team.
- **Roles:** brand owner, brand manager and operations manager each see only the actions they're allowed; a platform admin approves or rejects brands.
- **Catalog:** products with colour/size variants, per-variant SKUs, price overrides and images.
- **Orders:** stock is checked and reserved when an order is created, with row locks so two orders can't sell the last unit. Orders follow a fixed status flow, and cancelling or refunding returns stock exactly once.
- **Analytics:** revenue, orders, conversion rate, inventory turnover, best sellers and low stock, by day, week, month or all time.
- **Accounts:** sign-up with brand approval, team invites and role changes, password change and email password reset.

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    UI["React dashboard<br/>pages · TanStack Query · forms"]
    API["src/api/*.ts"]
    HTTP["http/: Axios + JWT"]
    MOCK["mock/: in-memory API<br/>(demo mode)"]
    UI --> API
    API -- "VITE_API_URL set" --> HTTP
    API -- "not set" --> MOCK
  end

  subgraph Server["Express API (/api/v1)"]
    MW["auth · roles · validation<br/>rate limits"]
    CTRL[controllers]
    SVC["services<br/>tenant scoping · stock locks · order state machine"]
    MW --> CTRL --> SVC
  end

  DB[("PostgreSQL<br/>TypeORM migrations")]

  HTTP -- "HTTPS + Bearer token" --> MW
  SVC --> DB
```

- **Frontend** ([`frontend/`](frontend)): a single-page React app. Each API area (`src/api/orders.ts`, `products.ts`, …) loads either the real HTTP client or the mock, depending on whether `VITE_API_URL` was set when the app was built. Only the one in use is downloaded. Both are typed against the same signatures, so the demo can't drift from the real API. The GitHub Pages build uses the mock.
- **Backend** ([`backend/`](backend)): routes declare auth, role and validation middleware; controllers handle HTTP; services hold the business rules and talk to Postgres through TypeORM. Every brand query is filtered by the signed-in user's brand, loaded from the database rather than taken from the request.
- **Orders and stock:** order creation runs in one transaction that locks the inventory rows (`SELECT … FOR UPDATE`, in a fixed order to avoid deadlocks), checks stock and decrements it. Concurrent orders for the last unit queue on the lock: one succeeds and the rest get a 409.

The backend README covers the [design decisions](backend/README.md#design-decisions) in more detail: sessions, multi-tenancy, concurrency, the order state machine, uploads and password reset.

## Tech stack

| App | Stack | Docs |
|---|---|---|
| [`backend/`](backend) | Node.js 22 · Express 5 · TypeScript · TypeORM · PostgreSQL · JWT · Swagger | [backend/README.md](backend/README.md) |
| [`frontend/`](frontend) | React 19 · Vite · TypeScript · React Router 7 · TanStack Query · React Hook Form + Zod · Tailwind CSS 4 · shadcn/ui · Recharts | [frontend/README.md](frontend/README.md) |

## Quick start

Each app has its own dependencies and runs on its own.

```bash
git clone https://github.com/ritik-mewada/stylecast_erp.git
cd stylecast_erp

# API on http://localhost:3000 (needs PostgreSQL and backend/.env; see backend/README.md)
cd backend && npm install && npm run migration:run && npm run seed && npm run dev

# Dashboard on http://localhost:5173 (in a second terminal)
cd frontend && npm install && cp .env.example .env.local && npm run dev
```

With `.env.local` in place the dashboard talks to your local API; sign in with an account from the backend seed (password `password`). Leave `.env.local` out to run the dashboard on its built-in mock instead, with no backend needed.

## CI/CD

- **Deploy** (`.github/workflows/deploy-pages.yml`): builds the dashboard in demo mode and publishes it to GitHub Pages. It runs after every merge to `main` that touches `frontend/`, and can also be run by hand.
- **CI** (`.github/workflows/ci.yml`): lints, typechecks and builds the frontend and the backend. It's **manual-only during development** (Actions tab → **Run workflow**); its push and pull-request triggers come back at the end of development by uncommenting them at the top of `ci.yml`.

## Repository layout

```
backend/           REST API
frontend/          Dashboard
.github/           CI and Pages deploy workflows
docs/plans/        Implementation plans
docs/screenshots/  README screenshots
TODO.md            Roadmap
```

## Status

- **Done:** the API and the dashboard, connected end to end, with migrations, demo seed data, rate limiting and a full OpenAPI spec. The dashboard is live on GitHub Pages in demo mode.
- **Next:** deploy the API (Render or Railway) and point the live dashboard at it, then add automated tests.

See [TODO.md](TODO.md) for the full roadmap.
