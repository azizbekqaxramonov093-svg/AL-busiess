# AI BUSINESS OS — Smarter Business. Bigger Growth.

All-in-one, multi-tenant AI-powered Business Operating System built for entrepreneurs, startups, SMBs, and global enterprises.

## Architecture Overview

- **`apps/api`**: NestJS + TypeScript + REST API (`/api/v1`) + Prisma ORM + PostgreSQL (`provider = "postgresql"`, with automatic embedded PGlite PostgreSQL-wire server for zero-setup local dev when `USE_EMBEDDED_PG="true"`).
- **`apps/web`**: Next.js (App Router) + React + TypeScript + Tailwind CSS + Recharts.
- **`apps/mobile`**: React Native + Expo + TypeScript sharing the same REST API.
- **`packages/shared`**: Shared Zod schemas, RBAC permission matrix, subscription plan limits, currencies, timezones, and i18n locale configs (`en`, `ru`, `uz`, plus `ar` RTL scaffold).

## Prerequisites

- Node.js 20+ (tested on Node.js v26.13.1)
- Optional for production: External PostgreSQL 15+, Redis, Stripe API keys, OpenAI or Gemini API keys, SMTP credentials.

## Installation

```bash
npm install
npm --workspace=packages/shared run build
npm --workspace=apps/api run db:generate
npm --workspace=apps/api run db:push
npm --workspace=apps/api run db:seed
```

## Environment Variables

Copy `.env.example` to `apps/api/.env` and `apps/web/.env.local`. Never commit real secrets.

Key variables:
- `DATABASE_URL`: PostgreSQL connection string.
- `USE_EMBEDDED_PG`: `"true"` to run embedded PGlite PostgreSQL wire server locally when no external Postgres is running.
- `JWT_ACCESS_SECRET` / `JWT_REFRESH_SECRET`: Strong random signing secrets.
- `REDIS_URL` *(optional)*: Redis connection string (falls back to in-memory TTL cache).
- `OPENAI_API_KEY` / `GEMINI_API_KEY` *(optional)*: External LLM keys (built-in Grounded Business Analyst works with live DB data without external keys).
- `STRIPE_SECRET_KEY` *(optional)*: Stripe key for live billing (transparent Sandbox mode when unset).

## Running the Application

1. **Start Backend API** (`http://localhost:4000/api/v1`):
   ```bash
   npm run dev:api
   ```
2. **Start Web App** (`http://localhost:3000`):
   ```bash
   npm run dev:web
   ```
3. **Start Mobile App (Expo)**:
   ```bash
   npm --workspace=apps/mobile run start
   ```

### Seeded Demo Accounts

- **Super Admin & Business Owner**: `admin@aibusinessos.com` / `Password123!`
- **Standard Tenant User**: `demo@nordictrade.com` / `Password123!`

## Testing & Verification

```bash
# Backend integration & strict tenant isolation tests (Jest + Supertest)
npm run test:api

# Mobile TypeScript check
npm run typecheck:mobile

# Production build
npm run build
```

## Security & Database Backup Guidance

- Strict `organizationId` scoping verified against `OrganizationMember` on every authenticated request.
- Passwords hashed with `bcryptjs` (cost 12); JWT access + rotated refresh tokens stored as hashed sessions.
- Helmet security headers, global rate limiting (`@nestjs/throttler`), Zod input validation, and safe MIME-filtered file uploads.
- **Database Backups**: In production with external PostgreSQL, schedule automated `pg_dump --format=custom` snapshots to encrypted object storage and test periodic `pg_restore` drills.
