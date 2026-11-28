# ABC Auto

A car marketplace and leasing platform: browse cars and collections, calculate credit options, request a trade-in, save favorites and leave reviews. Includes an admin panel for managing the catalog and content.

**Live demo:** https://mashin.vercel.app

## Architecture

A monorepo with two independent apps that talk only over HTTP:

```
backend/            REST API — Node.js, Express, TypeScript, Prisma, PostgreSQL
frontend/my-app/    Next.js (App Router), React, Tailwind CSS
```

### Backend

- Layered modules: `routes → controller → service → repository`
- Modules: auth, catalog, collections, credit, favorites, leads, purchases, content, admin
- JWT access + refresh tokens, bcrypt password hashing, role-based authorization
- Zod request validation, centralized error handler
- Security middleware: Helmet, CORS allow-list, rate limiting

### Frontend

- Pages: cars, credit, trade-in, favorites, reviews, blog, contacts, profile, login / register, admin

## Tech stack

Next.js · React · TypeScript · Tailwind CSS · Node.js · Express · Prisma · PostgreSQL (Supabase) · JWT · Zod

## Getting started

**Backend**

```bash
cd backend
npm install
cp .env.example .env     # DATABASE_URL, JWT secrets, CORS_ORIGIN, admin seed
npx prisma migrate dev
npm run seed:admin
npm run dev              # http://localhost:4000
```

**Frontend**

```bash
cd frontend/my-app
npm install
npm run dev              # http://localhost:3000
```
