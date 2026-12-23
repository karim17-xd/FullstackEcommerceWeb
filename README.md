# Fullstack E-Commerce Web *(Work in Progress)*

> **Status:** Early backend scaffold. The Express 5 server, TypeScript configuration, Drizzle Kit setup, and `/products` route structure are in place; database schema definitions, controller logic, and the frontend client are still under development.

## Current Structure

- `api/drizzle.config.ts` — Drizzle Kit configuration (PostgreSQL via `DATABASE_URL`)
- `api/src/index.ts` — Express app entry point (port 3000, mounts `/products`)
- `api/src/db/schema.ts` — Database schema (pending implementation)
- `api/src/routes/products/index.ts` — CRUD routes (`GET /`, `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id`)
- `api/src/routes/products/productsControllers.ts` — Route handler stubs (pending DB integration)

## Tech Stack (Backend API)

- **Runtime & Framework:** Node.js, Express 5, TypeScript (`tsx`)
- **Database & ORM:** PostgreSQL, Drizzle ORM, Drizzle Kit (`pg`, `postgres`)
- **Configuration:** `dotenv`

## Local Setup (API)

    git clone https://github.com/karim17-xd/FullstackEcommerceWeb.git
    cd FullstackEcommerceWeb/api
    npm install

Create an `api/.env` file with `DATABASE_URL=postgresql://user:password@localhost:5432/ecommerce`, then run:

    npx tsx src/index.ts

## Planned Milestones

- [ ] Define PostgreSQL tables in `api/src/db/schema.ts` and generate initial Drizzle migrations.
- [ ] Implement real database queries and input validation in `productsControllers.ts`.
- [ ] Add centralized error handling, authentication, and cart/order endpoints.
- [ ] Add automated API integration tests and build the frontend client.
