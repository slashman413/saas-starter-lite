# SaaS Starter Lite — Free, open-source multi-tenant Next.js boilerplate

> **Archived on 2027-01-02.** This repository is read-only and no longer maintained. The code stays available under the MIT license. Dependencies will not get security updates here, so update them before you deploy. The paid full version has been discontinued.

A starting point for a B2B SaaS, covering the free feature set: authentication, multi-tenancy, RBAC, and a Projects CRUD module.

**License:** MIT — free to use, modify, and ship in your own products.

**Stack:** Next.js 15 (App Router) · TypeScript · PostgreSQL · Prisma · Auth.js (NextAuth v5) · Tailwind CSS

附繁體中文產品導覽頁（[`docs/index.html`](docs/index.html)）— includes a Traditional Chinese (zh-TW) product tour.

## 🚀 Try it in 2 clicks

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fslashman413%2Fsaas-starter-lite&project-name=saas-starter-lite&repository-name=saas-starter-lite&env=AUTH_SECRET&envDescription=Random%2032-byte%20secret%20for%20session%20encryption&envLink=https%3A%2F%2Fgenerate-secret.vercel.app%2F32&stores=%5B%7B%22type%22%3A%22integration%22%2C%22integrationSlug%22%3A%22neon%22%2C%22productSlug%22%3A%22neon%22%2C%22protocol%22%3A%22storage%22%7D%5D)

Deploy provisions a Neon Postgres store and pushes the schema. Then open `/register` and create your account.

Want demo data on a throwaway deployment? Add the env var `SEED_DEMO=1`. It creates a login whose password is public, so leave it off on a real site.

> **Deployed an older version?** Every deploy used to create `owner@acme.test` / `password123`. Delete that user from your database.

---

## Features (Lite)

| Area | What's included |
|------|-----------------|
| **Auth** | Email/password (bcrypt) + OAuth (Google) via Auth.js v5, JWT sessions |
| **Multi-tenancy** | `Organization` + `Membership` + `User`; all data scoped by `organizationId` |
| **RBAC** | `OWNER` / `ADMIN` / `MEMBER` roles + central permission matrix (`lib/rbac.ts`) |
| **Projects CRUD** | Generic create/read/update/delete module — swap for your real entity |
| **Members** | Invite teammates by email; pending invitations tracked |

---

## Getting Started

```bash
# 1. Install
npm install

# 2. Configure
cp .env.example .env        # set DATABASE_URL + AUTH_SECRET (openssl rand -base64 32)

# 3. Database
npm run db:push             # create tables
npm run db:seed             # demo data → owner@acme.test / password123

# 4. Run
npm run dev                 # http://localhost:3000
```

---

## File structure

```
saas-starter-lite/
├── prisma/
│   ├── schema.prisma         # User, Account, Session, Organization, Membership, Invitation, Project
│   └── seed.ts               # demo org + user + projects
├── src/
│   ├── auth.ts               # Auth.js config (credentials + Google, JWT)
│   ├── middleware.ts          # route protection
│   ├── lib/
│   │   ├── prisma.ts         # Prisma client singleton
│   │   ├── tenant.ts         # session → { userId, organizationId, role }
│   │   ├── rbac.ts           # permissions + can()/assertCan()
│   │   └── api.ts            # route() wrapper, ok()/err(), error mapping
│   ├── components/ui.tsx     # Button/Input/Card primitives
│   └── app/
│       ├── page.tsx                      # Lite landing page
│       ├── (auth)/login, register
│       ├── (dashboard)/
│       │   ├── layout.tsx                # tenant-guarded shell + sidebar
│       │   ├── dashboard/                # overview (projects + members count)
│       │   ├── projects/                 # CRUD module
│       │   └── settings/members/         # member list + invite
│       └── api/
│           ├── auth/[...nextauth]/       # Auth.js
│           ├── register/                 # sign-up (user + org + owner membership)
│           ├── projects/ , projects/[id] # CRUD (RBAC + tenancy)
│           └── members/                  # list + invite
```

---

## Extending it

- **New business module:** copy the `Project` model + `api/projects` handlers + UI; tenancy and RBAC come for free.
- **New permission:** add to `PERMISSIONS` in `lib/rbac.ts`, grant it to roles, call `assertCan()`.

> Secure-by-default tenant isolation and centralized authorization — ready to extend into a real product.
