# CLAUDE.md — AI Assistant Guide for `project_mmo`

## Project Overview

`project_mmo` is a Next.js 14 SaaS/e-commerce application with user authentication, product catalog, shopping cart, and Stripe subscription payments. It uses the **App Router** (not Pages Router).

The project is in early development: several files contain large blocks of commented-out code representing older implementations that were replaced but not yet deleted.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript (with one `.js` file: `app/addcard/page.js`) |
| Styling | Tailwind CSS + global CSS (`app/globals.css`, `style/home.css`) |
| Database | PostgreSQL via Prisma ORM |
| Auth | NextAuth v5 (beta `^5.0.0-beta.18`) |
| Payments | Stripe (`^15.7.0`, API version `2024-04-10`) |
| Password hashing | bcrypt |
| UI icons | FontAwesome + Heroicons + Headless UI |
| HTTP client | Axios (installed, not yet used in visible code) |
| Email | Nodemailer (via NextAuth EmailProvider) |

---

## Directory Structure

```
project_mmo/
├── app/                          # Next.js App Router
│   ├── layout.tsx                # Root layout (wraps all pages with Navbar)
│   ├── page.tsx                  # Root route "/" (currently empty)
│   ├── globals.css               # Global Tailwind + CSS styles
│   ├── authButtons.tsx           # Client components: LoginButton, LogoutButton
│   ├── navbar/page.tsx           # Sidebar navbar (async server component)
│   ├── home/page.tsx             # /home — shows BuyButton + AccountSettingsButton
│   ├── register/page.tsx         # /register — user registration form
│   ├── connexion/page.tsx        # /connexion — sign-in form (has a known bug, see below)
│   ├── products/page.tsx         # /products — ENTIRELY COMMENTED OUT
│   ├── cart/page.tsx             # /cart — shopping cart view
│   ├── payment/page.tsx          # Payment modal component (used by cart)
│   ├── addcard/page.js           # AddCard modal form (product creation, JS not TS)
│   ├── buybutton/
│   │   ├── page.tsx              # BuyButton server action (Stripe Checkout)
│   │   └── userSetting.tsx       # AccountSettingsButton server action (Stripe Portal)
│   └── api/                      # API Route Handlers
│       ├── auth/
│       │   ├── [...nextauth]/route.ts  # NextAuth handlers (GET + POST)
│       │   └── create/route.ts         # POST /api/auth/create — register user
│       ├── productcreate/route.ts      # POST /api/productcreate — create product
│       ├── productGet/route.ts         # GET /api/productGet — list products
│       ├── addshoppindcart/route.ts    # POST /api/addshoppindcart — add to cart
│       ├── getcart/route.ts            # GET /api/getcart — fetch cart items
│       ├── webhooks/stripe/route.ts    # POST /api/webhooks/stripe — Stripe webhooks
│       ├── connexion/route.ts          # ENTIRELY COMMENTED OUT (old JWT login)
│       ├── create/route.ts             # ENTIRELY COMMENTED OUT (old user creation)
│       └── create-stripe-user/route.ts # ENTIRELY COMMENTED OUT
├── prisma/
│   ├── schema.prisma             # Database schema
│   └── dev.db                    # SQLite file (leftover; active DB is PostgreSQL)
├── src/lib/
│   ├── auth.ts                   # NextAuth config (export: handlers, auth, signIn, signOut)
│   ├── prisma.ts                 # Prisma singleton client (export: prisma)
│   └── stripe.ts                 # Stripe client (NOT exported — currently unused)
├── utils/
│   └── password.ts               # bcrypt helpers: hashPassword, verifyPassword
├── public/
│   └── assets/                   # Static images (logosite.png, yugi.jpg)
├── style/
│   └── home.css                  # Additional styles for body/html
├── tailwind.config.ts
├── tsconfig.json
├── next.config.mjs               # Empty Next.js config
└── package.json
```

---

## Development Commands

```bash
npm run dev      # Start development server on http://localhost:3000
npm run build    # Production build
npm run start    # Start production server
npm run lint     # Run ESLint
```

There are **no test scripts** currently configured.

### Database (Prisma)

```bash
npx prisma generate          # Regenerate Prisma Client after schema changes
npx prisma migrate dev       # Create and apply a new migration
npx prisma migrate deploy    # Apply migrations in production
npx prisma studio            # Open Prisma Studio GUI
```

---

## Environment Variables

Create a `.env` file at the project root (it is gitignored). Required variables:

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/dbname"

# NextAuth
SECRET_KEY="your-nextauth-secret"

# Google OAuth (for NextAuth Google provider)
AUTH_GOOGLE_ID="your-google-client-id"
AUTH_GOOGLE_SECRET="your-google-client-secret"

# Email (SMTP, for NextAuth EmailProvider)
EMAIL_FROM="noreply@yourdomain.com"
EMAIL_SERVER_HOST="smtp.yourdomain.com"
EMAIL_SERVER_PORT="587"
EMAIL_SERVER_USER="smtp-user"
EMAIL_SERVER_PASSWORD="smtp-password"

# Stripe
STRIPE_SECRET_KEY="sk_test_..."
```

---

## Database Schema

Defined in `prisma/schema.prisma`. The database provider is **PostgreSQL**.

### Models

**User**
- `id` (cuid), `name`, `email` (unique), `emailVerified`, `password` (bcrypt hash), `image`
- `plan`: enum `UserPlan` — `STARTER` (default) | `PRO` | `ENTREPRISE`
- `stripeCustomerId`: linked to Stripe Customer on first sign-in
- Relations: `Account[]`, `Session[]`, `Authenticator[]`

**Account**, **Session**, **VerificationToken**, **Authenticator** — standard NextAuth v5 models

> **WARNING**: The code references `prisma.cart` and `prisma.product` in API routes, but `Cart` and `Product` models are **missing from `schema.prisma`**. These routes will fail at runtime until the models are added and a migration is run.

---

## Authentication

Authentication is handled by **NextAuth v5** configured in `src/lib/auth.ts`.

**Providers**:
1. `CredentialsProvider` — email/password with bcrypt comparison
2. `EmailProvider` — magic link via SMTP (nodemailer)
3. `Google` — OAuth via `AUTH_GOOGLE_ID` / `AUTH_GOOGLE_SECRET`

**Session strategy**: JWT

**Stripe auto-provisioning**: On every `signIn` event, if the user does not yet have a `stripeCustomerId`, a Stripe Customer is created and saved to the database.

**Exports from `src/lib/auth.ts`**:
```typescript
import { handlers, auth, signIn, signOut } from "@/src/lib/auth";
```

**NextAuth route**: `app/api/auth/[...nextauth]/route.ts` re-exports `handlers`.

**Client-side sign-in/out**: Use `signIn()` / `signOut()` from `next-auth/react` (see `app/authButtons.tsx`).

**Server-side session**: Use `auth()` from `@/src/lib/auth` in server components and server actions.

---

## Stripe Integration

Three integration points:

### 1. Checkout (Subscription)
`app/buybutton/page.tsx` — `BuyButton` server component
- Uses a Next.js Server Action (`"use server"`)
- Looks up the user's `stripeCustomerId` from the DB
- Creates a Stripe Checkout session (subscription mode)
- Price ID: `process.env.NODE_ENV === "development"` → uses hardcoded `price_1OCOVEDU8TjLpENkGCHZfkok`; production price is **not yet set** (empty string)
- Redirects to Stripe Checkout

### 2. Billing Portal
`app/buybutton/userSetting.tsx` — `AccountSettingsButton` server component
- Creates a Stripe Billing Portal session
- Returns user to `http://localhost:3000/account/billing` (hardcoded, not parameterized)

### 3. Webhooks
`app/api/webhooks/stripe/route.ts`

Handled events:
| Event | Action |
|---|---|
| `checkout.session.completed` | Set user plan to `PRO` |
| `invoice.paid` | Set user plan to `PRO` |
| `invoice.payment_failed` | Set user plan to `STARTER` |
| `customer.subscription.deleted` | Set user plan to `STARTER` |

> **Note**: The webhook currently does **not** verify the Stripe signature (`stripe.webhooks.constructEvent`). This is a security gap — the endpoint accepts any POST body.

---

## Key Conventions

### Import Paths
The `@/*` alias maps to the project root:
```typescript
import { auth } from "@/src/lib/auth";
import { prisma } from "@/src/lib/prisma";
import { hashPassword } from "@/utils/password";
```

### Server vs Client Components
- Pages/components using `auth()`, Server Actions, or direct DB calls are **server components** (no `"use client"` directive)
- Pages/components using hooks (`useState`, `useEffect`, `useRouter`) must have `"use client"` at the top
- `app/navbar/page.tsx` is an `async` server component — it calls `auth()` directly
- `app/authButtons.tsx` is a client component wrapping `signIn`/`signOut`

### Server Actions
Server actions are defined inline with `"use server"` inside `formAction` handlers in `app/buybutton/page.tsx` and `app/buybutton/userSetting.tsx`.

### Prisma Client
Always import from `@/src/lib/prisma` (singleton pattern to avoid multiple instances in dev):
```typescript
import { prisma } from "@/src/lib/prisma";
// Some API routes use a default import (inconsistency):
import prisma from "../../../src/lib/prisma";
```
The singleton is exported as a named export `prisma`. Some older API routes use `import prisma from '...'` (default import) — this is an inconsistency to be aware of.

### Passwords
Use `hashPassword` / `verifyPassword` from `utils/password.ts` (bcrypt, salt rounds = 10). Never store plaintext passwords.

---

## Known Issues & Technical Debt

1. **Missing Prisma models**: `Cart` and `Product` models are referenced in API routes (`addshoppindcart`, `getcart`, `productGet`, `productcreate`) but are absent from `prisma/schema.prisma`. Adding these models and running `prisma migrate dev` is required before those routes work.

2. **`connexion/page.tsx` router bug**: Uses `import { useRouter } from 'next/router'` (Pages Router). This is an App Router project — it should be `import { useRouter } from 'next/navigation'`.

3. **`src/lib/stripe.ts` not exported**: The file creates a Stripe client but exports nothing. It is unused. Either export the instance or delete the file.

4. **Webhook signature not verified**: `app/api/webhooks/stripe/route.ts` does not call `stripe.webhooks.constructEvent()` to verify the request is genuinely from Stripe.

5. **Hardcoded URLs**: Success/cancel URLs in `BuyButton` and the billing portal return URL are hardcoded to `http://localhost:3000`. These need to use an environment variable for production.

6. **Hardcoded Stripe price ID**: The development price ID `price_1OCOVEDU8TjLpENkGCHZfkok` is hardcoded in `app/buybutton/page.tsx`. The production price ID is an empty string (will fail in production).

7. **Large commented-out blocks**: `app/register/page.tsx`, `app/connexion/page.tsx`, `app/products/page.tsx`, and several API routes contain old implementations in comments. These should be removed.

8. **Mixed JS/TS**: `app/addcard/page.js` is JavaScript; the rest of the project is TypeScript. It is listed explicitly in `tsconfig.json`'s `include` array.

9. **`tsconfig.json` includes non-existent files**: `app/api/db.ts` and `app/api/create.ts` are listed in `include` but do not exist.

10. **`prisma/dev.db`**: A SQLite file committed to the repo, likely a leftover from an earlier local setup. The active schema targets PostgreSQL.

11. **`app/page.tsx` (root route)** imports `Navbar` but never renders it, and the body is empty. The root route renders nothing visible.

---

## API Routes Reference

| Method | Route | Description | Status |
|---|---|---|---|
| GET/POST | `/api/auth/[...nextauth]` | NextAuth handlers | Active |
| POST | `/api/auth/create` | Register new user | Active |
| POST | `/api/productcreate` | Create a product | Active (needs `Product` model) |
| GET | `/api/productGet` | List all products | Active (needs `Product` model) |
| POST | `/api/addshoppindcart` | Add item to cart | Active (needs `Cart` model) |
| GET | `/api/getcart` | Get cart contents | Active (needs `Cart` model) |
| POST | `/api/webhooks/stripe` | Stripe webhook handler | Active (no signature verification) |
| POST | `/api/connexion` | Legacy JWT login | Fully commented out |
| POST | `/api/create` | Legacy user creation | Fully commented out |
| POST | `/api/create-stripe-user` | Legacy Stripe customer creation | Fully commented out |

---

## Page Routes Reference

| Route | File | Notes |
|---|---|---|
| `/` | `app/page.tsx` | Empty page |
| `/home` | `app/home/page.tsx` | Shows BuyButton + AccountSettingsButton |
| `/register` | `app/register/page.tsx` | Registration form; POSTs to `/api/auth/create` |
| `/connexion` | `app/connexion/page.tsx` | Sign-in form; has `next/router` bug |
| `/products` | `app/products/page.tsx` | Entirely commented out |
| `/cart` | `app/cart/page.tsx` | Shopping cart with Payment modal |
| `/payment` | `app/payment/page.tsx` | Payment modal (used as component, not standalone route) |

---

## UI Component Patterns

**Modal pattern**: Used for `Payment` (`app/payment/page.tsx`) and `AddCard` (`app/addcard/page.js`).
- Props: `isVisible: boolean`, `onClose: () => void`
- Returns `null` when `!isVisible`
- Renders a full-screen backdrop with centered content

**Navbar**: Fixed sidebar (240px wide), dark background. The root layout applies `marginLeft: "240px"` to `<main>`.

**Auth-aware rendering**: The Navbar server component calls `auth()` to conditionally show Login/Logout and Register links.

---

## Stripe Subscription Flow

1. User visits `/home`
2. User clicks **Buy product** (`BuyButton`)
3. Server action creates a Stripe Checkout session (subscription)
4. User is redirected to Stripe-hosted checkout
5. On success → redirected to `/sucess` (note: intentional or typo for `/success`)
6. Stripe sends webhook to `/api/webhooks/stripe`
7. Webhook sets `user.plan = "PRO"` in the database

To manage billing, users click **Account Settings** (`AccountSettingsButton`) which opens the Stripe Billing Portal.
