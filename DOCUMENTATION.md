# Local Health Finder — Project Documentation

> A community-powered directory of free and low-cost health services, built with Next.js 15, Supabase, and Tailwind CSS.

---

## Table of Contents
1. [Project Purpose](#1-project-purpose)
2. [Tech Stack](#2-tech-stack)
3. [High-Level Architecture](#3-high-level-architecture)
4. [Database Schema](#4-database-schema)
5. [File Structure](#5-file-structure)
6. [User Journeys & Flow Diagrams](#6-user-journeys--flow-diagrams)
7. [API Reference](#7-api-reference)
8. [Authentication Model](#8-authentication-model)
9. [Security Design](#9-security-design)
10. [Deployment Guide](#10-deployment-guide)
11. [Roadmap](#11-roadmap)

---

## 1. Project Purpose

Local Health Finder solves a real problem: **people in need of free or affordable healthcare don't know where to look.**

The app creates a trusted, community-curated directory where:
- **Residents** can search and filter local health services
- **Community members / social workers** can submit new services for listing
- **Admins** (e.g., nonprofit staff) review submissions before they go public

The key design principle: **open contribution, vetted publishing.** Anyone can submit, but only an authenticated admin can approve and make a listing live.

### Who is this for?
| User type | What they do |
|-----------|-------------|
| Resident in need | Browse/search services by category, city, keyword |
| Community contributor | Submit a clinic, food bank, or resource they know about |
| Admin (org staff) | Review pending submissions, approve or reject them |

---

## 2. Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Framework | **Next.js 15** (App Router) | Server Components, API routes, middleware — all in one |
| Database | **Supabase** (PostgreSQL) | Managed DB + Row Level Security + Auth out of the box |
| Auth | **Supabase Auth** via `@supabase/ssr` | Session cookies for server-side auth in Next.js |
| Styling | **Tailwind CSS v4** | Utility-first, no build config needed |
| Icons | **Lucide React** | Lightweight, consistent icon set |
| Notifications | **react-hot-toast** | Non-intrusive toast messages |
| Language | **TypeScript** | End-to-end type safety from DB schema to UI |
| Deployment | **Vercel** (recommended) | Built for Next.js, zero-config |

---

## 3. High-Level Architecture

```mermaid
graph TB
    subgraph Browser["Browser (Client)"]
        UI_Home["/ Homepage"]
        UI_List["/services — Listing"]
        UI_Detail["/services/id — Detail"]
        UI_Submit["/submit — Submit Form"]
        UI_Admin["/admin — Admin Panel"]
        UI_Login["/admin/login — Login"]
    end

    subgraph NextJS["Next.js 15 Server"]
        MW["Middleware\n(auth guard for /admin/*)"]
        SC["Server Components\n(SSR pages)"]
        AR["API Routes\n/api/services\n/api/submissions"]
    end

    subgraph Supabase["Supabase (Cloud)"]
        DB_SVC[("services\ntable")]
        DB_SUB[("submissions\ntable")]
        AUTH["Auth\n(admin sessions)"]
        RLS["Row Level Security\n(policy enforcement)"]
    end

    Browser -->|"HTTP requests"| MW
    MW -->|"valid session"| SC
    MW -->|"no session → redirect"| UI_Login
    SC --> AR
    AR -->|"anon key + RLS"| DB_SVC
    AR -->|"anon key + RLS"| DB_SUB
    AR -->|"service role key"| DB_SVC
    UI_Login -->|"signInWithPassword"| AUTH
    AUTH -->|"session cookie"| MW
```

---

## 4. Database Schema

### Entity Relationship Diagram

```mermaid
erDiagram
    SERVICES {
        uuid id PK
        text name
        text description
        text category
        text address
        text city
        char2 state
        text zip
        text phone
        text email
        text website
        jsonb hours
        float lat
        float lng
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    SUBMISSIONS {
        uuid id PK
        text service_name
        text description
        text category
        text address
        text city
        char2 state
        text zip
        text phone
        text email
        text website
        jsonb hours
        text submitter_name
        text submitter_email
        text status
        timestamptz reviewed_at
        timestamptz created_at
    }

    SUBMISSIONS ||--o{ SERVICES : "approved → copied into"
```

### Row Level Security Policies

| Table | Operation | Who | Rule |
|-------|-----------|-----|------|
| `services` | SELECT | Public (`anon`) | Only rows where `is_active = true` |
| `submissions` | INSERT | Public (`anon`) | Anyone can submit |
| `submissions` | SELECT | Admin only | Via `service_role` key in API route |
| `submissions` | UPDATE | Admin only | Via `service_role` key in API route |

### Category Values
`mental_health` · `food_bank` · `clinic` · `dental` · `vision` · `pharmacy` · `substance_use` · `housing` · `transportation` · `other`

### `hours` JSON shape (JSONB column)
```json
{
  "monday": "9am – 5pm",
  "tuesday": "9am – 5pm",
  "wednesday": "Closed",
  "thursday": "9am – 5pm",
  "friday": "9am – 3pm",
  "saturday": "10am – 2pm",
  "sunday": "Closed"
}
```

---

## 5. File Structure

```
local-health-finder/
├── src/
│   ├── app/                          # Next.js App Router
│   │   ├── layout.tsx                # Root layout (Navbar + Footer + Toaster)
│   │   ├── page.tsx                  # / — Homepage (hero, category grid, CTA)
│   │   ├── globals.css               # Tailwind import
│   │   ├── not-found.tsx             # Custom 404 page
│   │   ├── error.tsx                 # Global error boundary
│   │   │
│   │   ├── services/
│   │   │   ├── page.tsx              # /services — listing page shell
│   │   │   ├── ServicesList.tsx      # Client component (filters, pagination, fetch)
│   │   │   ├── loading.tsx           # Skeleton loader for /services
│   │   │   └── [id]/
│   │   │       ├── page.tsx          # /services/[id] — detail page (SSR)
│   │   │       └── loading.tsx       # Skeleton loader for detail page
│   │   │
│   │   ├── submit/
│   │   │   ├── page.tsx              # /submit — page shell
│   │   │   └── SubmitForm.tsx        # Client form with validation + toast
│   │   │
│   │   ├── admin/
│   │   │   ├── layout.tsx            # Admin layout (shows user email + logout)
│   │   │   ├── page.tsx              # /admin — panel shell
│   │   │   ├── AdminSubmissions.tsx  # Client component (tabs, expand, approve/reject)
│   │   │   ├── LogoutButton.tsx      # Client component (calls supabase.auth.signOut)
│   │   │   ├── loading.tsx           # Skeleton loader for admin panel
│   │   │   └── (auth)/               # Route group — excludes admin layout
│   │   │       └── login/
│   │   │           ├── page.tsx      # /admin/login — login page shell
│   │   │           └── LoginForm.tsx # Client form (email/password + show/hide)
│   │   │
│   │   └── api/
│   │       ├── services/
│   │       │   ├── route.ts          # GET /api/services (public, filterable)
│   │       │   └── [id]/
│   │       │       └── route.ts      # GET /api/services/[id] (public)
│   │       └── submissions/
│   │           ├── route.ts          # POST (public) + GET (admin-only)
│   │           └── [id]/
│   │               └── route.ts      # PATCH (admin-only: approve/reject)
│   │
│   ├── components/
│   │   ├── Navbar.tsx                # Sticky nav with mobile hamburger
│   │   └── ServiceCard.tsx           # Card used in listings grid
│   │
│   ├── constants/
│   │   └── categories.ts             # Labels + Tailwind color classes per category
│   │
│   ├── lib/
│   │   ├── supabase.ts               # Anon client + service-role client factory
│   │   ├── supabase-server.ts        # SSR server client (reads cookies via next/headers)
│   │   └── supabase-browser.ts       # Browser client (sets session cookies)
│   │
│   ├── middleware.ts                 # Runs before every /admin/* request
│   │
│   └── types/
│       └── database.ts               # TypeScript types (Service, Submission, Database)
│
├── supabase/
│   └── migrations/
│       └── 001_initial_schema.sql    # DB schema + RLS + GRANTs (run once)
│
├── .env.local                        # Real credentials (never commit)
├── .env.local.example                # Template for new developers
├── .npmrc                            # Points to public npm registry
├── next.config.ts
├── tsconfig.json
└── package.json
```

---

## 6. User Journeys & Flow Diagrams

### Journey 1: Resident Finding a Service

```mermaid
sequenceDiagram
    actor Visitor
    participant Browser
    participant NextServer as Next.js Server
    participant Supabase

    Visitor->>Browser: Go to /services?category=clinic
    Browser->>NextServer: GET /services?category=clinic
    NextServer-->>Browser: Render page shell (200)
    Browser->>NextServer: GET /api/services?category=clinic&limit=12
    NextServer->>Supabase: SELECT * FROM services WHERE category='clinic' AND is_active=true
    Supabase-->>NextServer: Returns 3 rows
    NextServer-->>Browser: { data: [...], total: 3 }
    Browser-->>Visitor: Shows 3 service cards

    Visitor->>Browser: Click "Community Health Clinic"
    Browser->>NextServer: GET /services/abc-123
    NextServer->>Supabase: SELECT * FROM services WHERE id='abc-123'
    Supabase-->>NextServer: Returns 1 row
    NextServer-->>Browser: SSR rendered detail page
    Browser-->>Visitor: Full detail: address, hours, phone, map link
```

### Journey 2: Community Member Submitting a Service

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant NextServer as Next.js Server
    participant Supabase

    User->>Browser: Go to /submit
    Browser->>NextServer: GET /submit
    NextServer-->>Browser: Render submission form
    User->>Browser: Fill form + click "Submit for review"
    Browser->>NextServer: POST /api/submissions (JSON body)
    NextServer->>NextServer: Validate required fields, email format, category
    NextServer->>Supabase: INSERT INTO submissions (status='pending')
    Supabase-->>NextServer: New row created
    NextServer-->>Browser: 201 Created
    Browser-->>User: Toast "Thank you! Under review" → redirect to /
```

### Journey 3: Admin Reviewing Submissions

```mermaid
sequenceDiagram
    actor Admin
    participant Browser
    participant Middleware
    participant NextServer as Next.js Server
    participant Supabase

    Admin->>Browser: Go to /admin
    Browser->>Middleware: GET /admin
    Middleware->>Supabase: getUser() via session cookie
    Supabase-->>Middleware: No session
    Middleware-->>Browser: 302 Redirect → /admin/login

    Admin->>Browser: Enter email + password
    Browser->>Supabase: signInWithPassword()
    Supabase-->>Browser: Set session cookie
    Browser->>Middleware: GET /admin
    Middleware->>Supabase: getUser()
    Supabase-->>Middleware: Valid user
    Middleware-->>Browser: Pass through
    Browser->>NextServer: GET /api/submissions?status=pending
    NextServer->>NextServer: Check session (401 if none)
    NextServer->>Supabase: SELECT * FROM submissions WHERE status='pending'
    Supabase-->>NextServer: 2 pending submissions
    NextServer-->>Browser: Renders submission cards

    Admin->>Browser: Click "Approve" on a submission
    Browser->>NextServer: PATCH /api/submissions/xyz (status: approved)
    NextServer->>NextServer: Check session (401 if none)
    NextServer->>Supabase: UPDATE submissions SET status='approved' (service_role)
    NextServer->>Supabase: INSERT INTO services (service_role, bypasses RLS)
    Supabase-->>NextServer: Success
    NextServer-->>Browser: { success: true }
    Browser-->>Admin: Toast "Service approved and published!"
```

### Authentication Flow

```mermaid
flowchart TD
    A[Request to /admin/*] --> B{Middleware:\nCheck session cookie}
    B -->|No session| C[Redirect to /admin/login]
    B -->|Valid session| D[Pass to Next.js renderer]
    C --> E[/admin/login page]
    E --> F[User enters\nemail + password]
    F --> G[supabase.auth.signInWithPassword]
    G -->|Error| H[Show error message]
    G -->|Success| I[Session cookie set]
    I --> J[router.refresh + push /admin]
    J --> D
    D --> K[admin/layout.tsx:\nCheck user again]
    K -->|No user| C
    K -->|User exists| L[Render admin sub-header\n+ children]
```

---

## 7. API Reference

### Public Endpoints

#### `GET /api/services`
Returns active services. Supports filtering and pagination.

| Param | Type | Description |
|-------|------|-------------|
| `q` | string | Search name + description |
| `category` | string | Filter by category slug |
| `city` | string | Filter by city (case-insensitive) |
| `state` | string | Filter by 2-letter state code |
| `zip` | string | Filter by ZIP code |
| `limit` | number | Max results (default 20, max 100) |
| `offset` | number | Pagination offset (default 0) |

**Response:**
```json
{
  "data": [{ "id": "...", "name": "...", ... }],
  "total": 42,
  "limit": 20,
  "offset": 0
}
```

#### `GET /api/services/[id]`
Returns a single active service by UUID.

#### `POST /api/submissions`
Submits a new service for review. Public endpoint.

**Body (JSON):**
```json
{
  "service_name": "string (required)",
  "description": "string (required)",
  "category": "clinic | food_bank | ... (required)",
  "address": "string (required)",
  "city": "string (required)",
  "state": "2-letter code (required)",
  "zip": "string (required)",
  "phone": "string (optional)",
  "email": "string (optional)",
  "website": "URL (optional)",
  "hours": { "monday": "9am-5pm", ... },
  "submitter_name": "string (optional)",
  "submitter_email": "email (optional)"
}
```

### Admin-Only Endpoints (require session cookie)

#### `GET /api/submissions`
Lists submissions by status.

| Param | Type | Default |
|-------|------|---------|
| `status` | `pending\|approved\|rejected` | `pending` |
| `limit` | number | 20 |
| `offset` | number | 0 |

#### `PATCH /api/submissions/[id]`
Approves or rejects a submission. On approval, automatically creates a live service entry.

**Body:** `{ "status": "approved" | "rejected" }`

---

## 8. Authentication Model

```mermaid
graph LR
    subgraph "Supabase Clients"
        C1["supabase.ts\n(anon client)\nModule-level singleton\nFor public API routes"]
        C2["supabase-server.ts\ncreateClient()\nCookie-aware\nFor admin API + layouts"]
        C3["supabase-browser.ts\ncreateClient()\nBrowser-side\nFor LoginForm + LogoutButton"]
        C4["createServiceRoleClient()\nBypasses RLS\nAdmin write operations only"]
    end

    API_PUB["Public API routes\n/api/services/*"] --> C1
    API_ADM["Admin API routes\nGET /api/submissions"] --> C2
    API_PATCH["PATCH /api/submissions/id\n(approve/reject)"] --> C2
    API_PATCH --> C4
    LAYOUT["admin/layout.tsx\nserver component"] --> C2
    MW["middleware.ts"] --> C2
    LOGIN["LoginForm.tsx"] --> C3
    LOGOUT["LogoutButton.tsx"] --> C3
```

### Supabase Keys Explained

| Key | Scope | Used where |
|-----|-------|-----------|
| `NEXT_PUBLIC_SUPABASE_URL` | Public | Everywhere (identifies your project) |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Public, RLS-limited | Client + server, respects RLS |
| `SUPABASE_SERVICE_ROLE_KEY` | **Server only, never browser** | Admin PATCH only — bypasses all RLS |

---

## 9. Security Design

### Layered Defence

```
Request → [1. Middleware] → [2. API Route auth check] → [3. RLS policy] → Database
```

1. **Middleware** — Redirects unauthenticated users away from all `/admin/*` URLs before any page renders
2. **API route check** — `GET /api/submissions` and `PATCH /api/submissions/[id]` each verify the session independently (defence in depth — if middleware is misconfigured, the API still returns 401)
3. **RLS** — Database-level enforcement: even if both layers above fail, PostgreSQL will block unauthorised reads/writes

### What the public CAN do
- Read any `service` where `is_active = true`
- Insert a new `submission`

### What the public CANNOT do (even with direct Supabase calls)
- Read submissions (no SELECT policy for anon)
- Update or delete anything
- Write directly to `services` (no INSERT policy for anon)

---

## 10. Deployment Guide

### Recommended: Vercel + Supabase (both have free tiers)

```mermaid
flowchart LR
    A[1. Push to GitHub] --> B[2. Import to Vercel]
    B --> C[3. Add env vars\nin Vercel dashboard]
    C --> D[4. Deploy]
    D --> E[5. Add custom domain\noptional]
    E --> F[Live!]
```

#### Step 1 — Push code to GitHub
```bash
git init
git add .
git commit -m "initial commit"
# Create a new repo on github.com, then:
git remote add origin https://github.com/YOUR_USERNAME/local-health-finder.git
git push -u origin main
```

#### Step 2 — Deploy to Vercel
1. Go to [vercel.com](https://vercel.com) → **Add New Project**
2. Import your GitHub repository
3. Framework will be auto-detected as **Next.js**

#### Step 3 — Add environment variables in Vercel
In your Vercel project → **Settings → Environment Variables**, add:

| Key | Value |
|-----|-------|
| `NEXT_PUBLIC_SUPABASE_URL` | `https://your-project-ref.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Your anon/public key |
| `SUPABASE_SERVICE_ROLE_KEY` | Your service_role key |

#### Step 4 — Configure Supabase for production

In **Supabase → Authentication → URL Configuration**:
- **Site URL**: `https://your-app.vercel.app`
- **Redirect URLs**: `https://your-app.vercel.app/**`

#### Step 5 — Custom domain (optional)
- Buy a domain (Namecheap, Cloudflare Registrar, etc.)
- In Vercel → **Settings → Domains** → add your domain
- Update the DNS records as instructed by Vercel

---

### Environment Variables Summary

```bash
# .env.local (development) — never commit this file

# Supabase — from Settings > API in your project dashboard
NEXT_PUBLIC_SUPABASE_URL=https://xxxxxxxxxxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Google Maps — from console.cloud.google.com (for map feature)
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=AIzaSy...
```

---

## 11. Roadmap

### In Progress / Next Up

| Priority | Feature | Details |
|----------|---------|---------|
| 🔴 High | **Google Maps integration** | Map view on `/services` showing pins; mini-map on detail page |
| 🔴 High | **"Near me" search** | Use `navigator.geolocation` + PostGIS distance query |
| 🟡 Medium | **Admin: edit/deactivate services** | Manage live services from admin panel |
| 🟡 Medium | **Email notifications** | Notify submitter when their submission is approved/rejected (Resend or SendGrid) |
| 🟡 Medium | **Favorites (localStorage)** | Bookmark services without requiring login |
| 🟢 Nice-to-have | **Sitemap + robots.txt** | Basic SEO |
| 🟢 Nice-to-have | **OpenGraph tags** | Rich link previews on social media |
| 🟢 Nice-to-have | **Share button** | Copy-to-clipboard on service detail page |
| 🟢 Nice-to-have | **Print view** | Print-friendly service detail (address + hours) |

### Future Scope (v2)

- **Multi-city / multi-region** support
- **User accounts** — save favourites, review history
- **Service ratings / reviews** — community feedback
- **Multilingual support** — Spanish, Somali, Hmong (common in Minneapolis/St. Paul)
- **Mobile app** (React Native / Expo with shared Supabase backend)
- **Bulk import** — CSV upload for orgs with many listings
- **Webhook notifications** — Slack/email alert to admin on new submission

---

*Documentation generated: July 2026*
