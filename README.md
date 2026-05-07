# Noil

<p align="center">
  <strong>Less Oil, Same Taste, Better Life.</strong><br />
  A modern wellness platform for tracking cooking oil consumption and improving healthy lifestyle habits.
</p>

<p align="center">
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white" alt="React" /></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript" /></a>
  <a href="https://vitejs.dev/"><img src="https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white" alt="Vite" /></a>
  <a href="https://supabase.com/"><img src="https://img.shields.io/badge/Supabase-Postgres%20%2B%20Auth-3ECF8E?logo=supabase&logoColor=white" alt="Supabase" /></a>
  <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" /></a>
  <img src="https://img.shields.io/badge/License-Not%20Specified-lightgrey" alt="License not specified" />
</p>

## Project Title
**Noil - Oil Wellness Platform**

## Overview
Noil is a React + Supabase web application focused on helping users reduce cooking oil consumption through:
- structured intake tracking
- personalized wellness insights
- healthier recipe discovery
- gamified progress systems
- social/community participation
- role-based dashboards and operations

The codebase combines a Vite single-page frontend with Supabase Postgres, Auth, Row-Level Security, and Edge Functions for AI-assisted and operational workflows.

## Features
- 📊 **Oil Tracking**: Daily logs, bottle tracking, and progress views
- 🔍 **Barcode Intelligence**: Barcode-based product lookup and alternatives
- 🍽️ **Recipe Experience**: FitMeal flows plus AI-powered recipe generation
- 🏆 **Gamification**: Points, rewards, achievements, and milestones
- 👥 **Community**: User posts, interactions, and direct messaging
- 🏪 **Restaurant Flows**: Application, approval, and certification support
- 🧠 **Role-Based Access**: Admin and policymaker dashboard experiences
- 🌐 **Localization**: English and Hindi language support

## Tech Stack
| Layer | Stack |
|---|---|
| Frontend | React 18, TypeScript, Vite, React Router |
| UI System | Tailwind CSS, shadcn/ui, Radix UI, Lucide |
| Data & Auth | Supabase Postgres, Supabase Auth, RLS |
| APIs | Supabase Edge Functions (Deno) |
| Data Fetching | TanStack React Query |
| Forms & Validation | React Hook Form, Zod |
| Visualization/Export | Recharts, html2canvas, jsPDF |
| i18n | i18next, react-i18next |
| Quality Tooling | ESLint, Vitest |

## Architecture
Noil uses a **frontend + managed backend** architecture.

```mermaid
flowchart LR
    U[User Browser] --> FE[React SPA\nVite + TypeScript]
    FE --> SA[Supabase Auth]
    FE --> DB[(Supabase Postgres\nRLS + Migrations)]
    FE --> EF[Supabase Edge Functions]
    EF --> DB
    EF --> EXT[External Providers\nAI Gateway + Resend]
```

### Major responsibilities
- **Frontend (`src/`)**: UI, routing, interaction logic, and user flows
- **Supabase DB (`supabase/migrations/`)**: schema evolution, policies, and permissions
- **Edge Functions (`supabase/functions/`)**: server-side endpoints for advanced features

### Request flow (example)
```mermaid
sequenceDiagram
    participant User
    participant SPA as React SPA
    participant Auth as Supabase Auth
    participant DB as Supabase Postgres
    participant FN as Edge Function
    participant EXT as External API

    User->>SPA: Sign in / interact
    SPA->>Auth: Authenticate user
    Auth-->>SPA: Session + access token
    SPA->>DB: Read/write app data (RLS enforced)
    SPA->>FN: Invoke function endpoint (JWT where enabled)
    FN->>DB: Query/update server-side data
    FN->>EXT: Call AI/email provider (if needed)
    FN-->>SPA: Response payload
    SPA-->>User: Render updated UI
```

## Folder Structure
```text
.
├── public/                      # Static assets
├── src/
│   ├── components/              # Reusable UI and feature components
│   ├── hooks/                   # Feature/data hooks
│   ├── i18n/                    # i18n setup and locale dictionaries
│   ├── integrations/supabase/   # Supabase client + generated DB types
│   ├── lib/                     # Shared utility/domain helpers
│   └── pages/                   # Route-level pages
├── supabase/
│   ├── config.toml              # Function-level Supabase settings
│   ├── functions/               # Edge Function endpoints
│   └── migrations/              # SQL migrations and policies
├── package.json
└── .replit
```

## Installation
### Prerequisites
- Node.js 20+ (recommended)
- npm

### Quick Start
```bash
npm install
npm run dev
```

### Scripts
| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run build:dev` | Build in development mode |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint |

## Environment Variables
Create `.env` in the project root for frontend variables.
Edge-function secrets are required in your Supabase project environment.

| Variable | Scope | Required | Purpose |
|---|---|---|---|
| `VITE_SUPABASE_URL` | Frontend | Yes | Supabase project URL |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Frontend | Yes | Client publishable key |
| `VITE_SUPABASE_PROJECT_ID` | Frontend | Optional | Project identifier |
| `SUPABASE_URL` | Edge Functions | Yes | Supabase URL used server-side |
| `SUPABASE_ANON_KEY` | Edge Functions | Yes (some functions) | Anon key for specific function logic |
| `SUPABASE_SERVICE_ROLE_KEY` | Edge Functions | Yes (privileged operations) | Elevated DB/API access |
| `LOVABLE_API_KEY` | Edge Functions | Yes (AI flows) | API key for AI-backed requests |
| `RESEND_API_KEY` | Edge Functions | Yes (email flow) | API key for sending approval emails |

> Note: `.env.example` is currently not included in this repository.

## Usage
### Standard flow
1. Visit `/` and authenticate at `/auth`
2. Complete profile flow when prompted
3. Track consumption from tracker modules
4. Explore recipes/discover content and recommendations
5. Join challenges, earn rewards, and monitor milestones
6. Engage through community and messaging features

### Role-gated areas
- **Admin**: Restaurant application review and operations
- **Policymaker/Admin**: Policy dashboard and analytics views

## API Endpoints
Noil uses direct Supabase access + Supabase Edge Functions.

Base format:
`https://<project-ref>.supabase.co/functions/v1/<function-name>`

| Endpoint | Method | Purpose | JWT Verification |
|---|---|---|---|
| `lookup-barcode` | POST | Lookup product metadata by barcode | Enabled |
| `suggest-oil-alternatives` | POST | Suggest healthier oil substitutions | Enabled |
| `generate-recipe` | POST | Generate recipe suggestions | Enabled |
| `chat` | POST | AI chat assistant functionality | Enabled |
| `generate-challenge-token` | POST | Create challenge token | Enabled |
| `validate-challenge-token` | POST | Validate challenge token | Enabled |
| `certify-restaurant` | POST | Restaurant certification operation | Disabled |
| `consumption-audit` | POST | Consumption audit workflow | Not explicitly configured in `supabase/config.toml` |
| `send-approval-email` | POST | Approval notification email flow | Not explicitly configured in `supabase/config.toml` |
| `compute-habit-stability` | POST | Habit stability score processing | Not explicitly configured in `supabase/config.toml` |

## Screenshots placeholders
Add screenshots (recommended path convention):
- `docs/screenshots/landing.png`
- `docs/screenshots/tracker.png`
- `docs/screenshots/community.png`
- `docs/screenshots/admin-or-policy-dashboard.png`

## Deployment
### Current repository signals
- Replit configuration is present in `.replit`
- Build command configured around `npm run build`

### Not currently present
- Dockerfile / Docker Compose
- Kubernetes manifests
- GitHub Actions CI/CD workflows

For non-Replit hosting, deploy static Vite build artifacts and configure all required Supabase/Edge Function environment secrets.

## Future Improvements
- Add `.env.example` for faster onboarding
- Add CI (lint, test, build checks)
- Add E2E test coverage for core user journeys
- Add OpenAPI-like function request/response documentation
- Add containerized deployment templates
- Add architecture and product screenshots/diagrams

## Contributors
Contributors metadata is not currently defined in this repository.

Suggested additions:
- `CONTRIBUTING.md`
- `CODE_OF_CONDUCT.md`
- explicit maintainer/contributor list

## License
No `LICENSE` file is currently present in the repository.
