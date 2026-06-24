# EdhiConnect Admin Portal

Frontend-only web portal for **EdhiConnect** — a humanitarian NGO operations management system for Edhi Foundation staff.

## Stack

- React 18 + TypeScript
- Vite
- Tailwind CSS v4
- React Router DOM
- Shadcn/UI-style components
- Framer Motion
- React Hook Form + Zod
- Axios (placeholder endpoints)
- Zustand (auth state)
- Recharts (dashboard analytics)

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

## Demo Login

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@edhiconnect.org | admin123 |
| Staff | staff@edhiconnect.org | staff123 |
| Volunteer Manager | manager@edhiconnect.org | manager123 |

Select the matching role on the login page.

## Modules

- **Dashboard** — Analytics, charts, recent activity
- **Emergency Management** — Cases, filters, detail views, timeline
- **Donation Management** — Donations, campaigns, donors, transparency, approvals
- **Resource & Inventory** — Stock tracking, allocations, warehouses
- **Blood Bank** — Inventory, requests, donor database
- **Volunteer Management** — Profiles, skills, tasks, performance
- **Missing Persons** — Records, match suggestions, reunification
- **Shelter Management** — Occupancy, food distribution, assignments
- **Reports & Transparency** — Export UI (PDF/CSV placeholders)
- **Notifications Center** — Alerts and activity feed
- **Settings** — Profile, organization, roles, security

## Project Structure

```
src/
├── components/     # UI + common + layout + charts
├── pages/          # Feature pages by module
├── layouts/        # Auth + Dashboard layouts
├── hooks/          # Custom hooks
├── lib/            # Utils + Firebase placeholder
├── services/       # API + Auth services
├── types/          # TypeScript interfaces
├── data/mock/      # Mock JSON data
├── routes/         # Routing + protected routes
└── store/          # Zustand stores
```

## Firebase Integration

Firebase is not connected yet. When ready:

1. Copy `.env.example` to `.env` and add Firebase credentials
2. Install Firebase: `npm install firebase`
3. Uncomment setup in `src/lib/firebase.ts`
4. Replace mock auth in `src/services/auth.service.ts`

## API Integration

Axios is configured in `src/services/api.ts` with placeholder endpoints. Connect your backend by setting `VITE_API_BASE_URL` in `.env`.

## Build

```bash
npm run build
npm run preview
```
