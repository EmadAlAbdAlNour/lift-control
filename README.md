# Lift Control

Lift Control is a full-stack web platform for an elevator-specialized company (installation + maintenance), built from the project blueprint.

## Stack

- Next.js 16 (App Router)
- TypeScript
- Tailwind CSS
- Prisma + PostgreSQL
- Zod validation
- Cookie session auth (JWT + DB-backed session records)

## Features Implemented

- Public marketing website for services/projects
- Authentication: register, login, logout, reset-password request, refresh session
- Role model: user, supervisor, admin
- Protected pages and role checks (dashboard/settings/admin)
- Dashboard, catalog list/detail, settings, admin panel
- CRUD API for core content
- Unified API validation/error responses
- Rate limiting + security headers
- Integration scaffolds: email, analytics, storage, payment
- CI pipeline (lint + build + DB sync/seed)

## Project Routes

- `/` homepage
- `/auth/login`
- `/auth/register`
- `/auth/reset-password`
- `/dashboard`
- `/catalog`
- `/catalog/[id]`
- `/projects`
- `/projects/[id]`
- `/settings`
- `/admin`

## API Routes

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `POST /api/auth/refresh`
- `POST /api/auth/reset-password`
- `POST /api/auth/reset-password/confirm`
- `GET, POST /api/content`
- `GET, PUT, DELETE /api/content/:id`
- `GET /api/users`
- `POST /api/users`
- `PUT, DELETE /api/users/:id`
- `GET, PUT /api/settings`

## Local Setup

1. Install dependencies:

```bash
npm install
```

2. Create env file:

```bash
copy .env.example .env
```

3. Set PostgreSQL credentials in `.env` (`DATABASE_URL`, `DIRECT_URL`, `JWT_SECRET`).

Optional but recommended for production uploads:
- `STORAGE_PROVIDER=vercel-blob`
- `BLOB_READ_WRITE_TOKEN=<your token>`

Generate the Prisma client and synchronize your disposable local database:

```bash
npm run db:generate
npm run db:push
```

The demo seed is optional and destructive. Run it only after configuring the explicit local-only seed variables described below.

4. Run app:

```bash
npm run dev
```

## Demo seed safety

The demo seeder **deletes existing application records before inserting sample data**. It is intended only for a disposable local database and refuses to run in production.

Set these values in your local, untracked `.env` file before running it:

- `ALLOW_DESTRUCTIVE_DEMO_SEED=true`
- `SEED_ADMIN_PASSWORD`
- `SEED_SUPERVISOR_PASSWORD`
- `SEED_USER_PASSWORD`

Each seed password must be unique and at least 16 characters. No default login credentials are published or embedded in the seed script. Never run the demo seeder against a production or valuable database.

If this application was previously deployed with historical demo credentials, treat those credentials as compromised: change the affected account passwords and revoke existing sessions in the live application.

## Production Checks

```bash
npm run lint
npm run build
```

## Environment Variables

Required:

- `DATABASE_URL`
- `DIRECT_URL`
- `JWT_SECRET`

Optional integration vars:

- `RESEND_API_KEY`
- `RESEND_FROM`
- `STORAGE_PROVIDER`
- `BLOB_READ_WRITE_TOKEN`
- `STORAGE_UPLOAD_URL`
- `ANALYTICS_PROVIDER`
- `PAYMENT_PROVIDER`
- `NEXT_IMAGE_HOSTS` (comma-separated, defaults to `images.unsplash.com`)
