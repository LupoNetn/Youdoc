# Youdoc

A cross-platform health-management mobile app — medications, health records, medical history, emergency contacts, health tracking, articles and a symptom-checker flow — built with Expo / React Native and TypeScript.

> **Status:** work in progress, originally created with [Rork](https://rork.com) (see `app.json`). This is a personal/learning project, not a medical device and not a substitute for professional medical advice. Screens that mention HIPAA/privacy are in-app copy; no compliance certification is claimed or verified here.

## Overview

Youdoc (also referred to as “Carepoint” in some in-repo docs and screens) puts a user's day-to-day health information in one phone app: what medication to take today, their records and history, who to contact in an emergency, and educational content to read. The repository contains a large Expo Router app, a REST API client for an external backend, and — in parallel — an in-repo Hono + tRPC + Supabase backend. Being explicit about which path is actually wired up matters, so that split is documented under [Architecture](#architecture) and [Limitations](#limitations--roadmap).

## Features (verified in code)

- **Onboarding & auth flows** — welcome/onboarding screens, sign-up, sign-in, forgot/reset/change password, email-OTP verification and Google auth request handling (`app/`, `components/auth/`, `contexts/AuthContext.tsx`, `lib/api/auth.ts`).
- **Dashboard** — greeting, health-tracker summary (heart rate, steps, sleep, calories), today's medications and shortcuts (`components/DashboardScreen.tsx`).
- **Medications** — list, add/edit medication, mark taken, today's schedule and calendar data via the API client (`components/MyMedicationScreen.tsx`, `components/AddMedicationScreen.tsx`, `contexts/MedicationContext.tsx`, `lib/api/medication.ts`).
- **Health records & medical history** — records list, plus conditions, surgeries and allergies (`components/HealthRecordsScreen.tsx`, `components/MedicalHistoryScreen.tsx`, `lib/api/health-records.ts`, `lib/api/medical-history.ts`).
- **Emergency contacts** — CRUD, primary-contact and stats endpoints in the client (`components/EmergencyContactsScreen.tsx`, `lib/api/emergency-contacts.ts`).
- **Health tracking & devices** — health data, goals, insights and connected-device state through the API (`contexts/HealthTrackerContext.tsx`, `lib/api/health-tracking.ts`, `components/ConnectedDevicesScreen.tsx`). Platform sync itself is still stubbed — see Limitations.
- **Notifications** — notification list/preferences and device-token registration in the client (`components/NotificationsScreen.tsx`, `lib/api/notifications.ts`).
- **Symptom checker** — a multi-step symptom-assessment UI with results/recommendations screens (`components/SymptomCheckerScreen.tsx`). This is an in-app flow, not a verified diagnostic engine.
- **Health articles & glossary** — bundled article content in `constants/articles.ts`, a glossary in `constants/glossary.ts`, and article API calls in `lib/api/articles.ts`.
- **Profile, settings & account screens** — profile editing, settings, subscription, privacy/terms, data-download and connected-devices screens (`app/profile.tsx`, `app/settings.tsx`, and related routes).
- **Medical grocery & see-a-doctor screens** — cart-style grocery UI (`components/MedicalGroceryScreen.tsx`) and consultation option cards (`components/SeeDoctorScreen.tsx`); the latter's cards currently have no press handlers.
- **Theming** — light/dark theme contexts and a bundled Readex Pro font (`contexts/ThemeContext.tsx`, `assets/fonts/`).

## Architecture

The app that actually runs is the Expo client. Screens read/write through React Context providers (wired in `app/_layout.tsx`), which use TanStack React Query on top of the typed REST client in `lib/api/`. Tokens and the cached user are kept in AsyncStorage, and the client refreshes the access token on expiry (`lib/api/client.ts`). The REST backend it talks to (documented in [`docs/`](docs/README.md) as Django + Django REST Framework + JWT) is **not** in this repository — only its API docs and some compiled `__pycache__` artefacts are.

Separately, `backend/` contains a Hono server exposing tRPC procedures (`profile`, `medications`, `healthRecords`, `emergencyContacts`, `medicalHistory`) backed by Supabase, with a Postgres schema and Row Level Security policies in `backend/database/schema.sql` (profiles, medications, health_records, medical_conditions, surgeries, allergies, emergency_contacts, health_tracker_data, connected_devices, appointments, symptom_logs, user_preferences, audit_logs). A tRPC client exists in `lib/trpc.ts`, but no screen currently calls it — treat this as an alternative/parallel backend, not the live data path.

```mermaid
flowchart TD
    subgraph Client["Expo / React Native app"]
        Routes["app/ — Expo Router routes"]
        Screens["components/ — screens and UI"]
        Ctx["contexts/ — Auth, Medication, HealthTracker, Records, History, Contacts, Notifications, Theme"]
        RQ["TanStack React Query"]
        Api["lib/api/ — typed REST client, token refresh, AsyncStorage tokens"]
        Local["constants/ — bundled articles and glossary"]
        Routes --> Screens --> Ctx --> RQ --> Api
        Screens --> Local
    end
    Api -->|"HTTPS + Bearer JWT"| Django["External REST backend - Django/DRF per docs/, not in this repo"]

    subgraph Alt["In-repo alternative backend - not wired to screens"]
        Hono["backend/hono.ts — Hono + CORS"]
        TRPC["backend/trpc/ — protected procedures"]
        Supa["Supabase Postgres + Auth - schema.sql with RLS"]
        Hono --> TRPC --> Supa
    end
    Client -.->|"lib/trpc.ts client exists, unused by screens"| Hono
```

### Request flow (wired path)

```mermaid
sequenceDiagram
    participant S as Screen
    participant C as Context provider
    participant Q as React Query
    participant A as lib/api client
    participant B as External REST API
    S->>C: e.g. useMedication()
    C->>Q: useQuery, enabled only when authenticated + token present
    Q->>A: medicationService.getMedications()
    A->>B: GET /medications/ with Bearer token
    B-->>A: JSON
    A-->>Q: typed result, refresh + retry on token expiry
    Q-->>S: cached data, invalidated after mutations
```

## Tech stack

| Area | Technology (from `package.json`) |
| --- | --- |
| App | Expo 53, React Native 0.79, React 19, Expo Router 5, TypeScript |
| Data fetching | TanStack React Query 5, `@nkzw/create-context-hook`, Zustand (installed) |
| Storage | `@react-native-async-storage/async-storage` |
| REST client | `fetch`-based client in `lib/api/` with JWT refresh |
| Alternative backend | Hono 4, tRPC 11, Supabase JS, Zod, SuperJSON |
| UI | Lucide React Native, Expo vector icons, NativeWind (installed), Readex Pro font |
| Tooling | Bun (lockfile `bun.lock`), ESLint via `expo lint` |

## Project structure

```text
app/                  Expo Router routes (tabs, auth, dashboard, records, …)
components/           Screen components, auth/onboarding flows, ui/ primitives
contexts/             Context providers wired in app/_layout.tsx
lib/api/              Typed REST client + per-domain services
lib/health/           Apple Health / Google Fit service stubs (TODO)
lib/supabase.ts       Supabase client (alternative path)
lib/trpc.ts           tRPC client (alternative path, unused by screens)
backend/              Hono + tRPC server, Supabase schema & types
constants/            Bundled articles, glossary, colours, fonts
docs/                 External Django API documentation
assets/               Images and fonts
app.json              Expo configuration
```

Note: there are also stray artefacts in the repo (a nested `Users/thomas/Desktop/Youdoc/` folder and `__pycache__` directories) that are not part of the app structure.

## Getting started

Prerequisites: Node.js and [Bun](https://bun.sh/docs/installation) (per the original Rork template), plus Expo Go / the Rork app on a device, or an iOS/Android simulator.

```bash
bun i              # install dependencies
bun run start      # start via Rork/Expo, then scan the QR code or press i / a
bun run start-web  # web preview
bun run lint       # expo lint
```

These are the real scripts from `package.json` (`start`, `start-tunnel`, `start-web`, `start-web-dev`, `lint`); the start scripts invoke `bunx rork start` with this project's Rork id.

The wired REST features need a reachable backend: set `EXPO_PUBLIC_API_BASE_URL` to your API origin (see below). Without it, the client falls back to a hard-coded default URL in `lib/api/client.ts`, which may not be running.

### Environment variables

Names only — copy `.env.example` to `.env` and fill in your own values. Never commit a real `.env`.

| Variable | Used by |
| --- | --- |
| `EXPO_PUBLIC_API_BASE_URL` | REST client base URL (`lib/api/client.ts`) |
| `EXPO_PUBLIC_GOOGLE_CLIENT_ID` | Google auth flow |
| `EXPO_PUBLIC_SUPABASE_URL` | Supabase client / server (alternative backend) |
| `EXPO_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key (alternative backend) |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-side only, for `backend/lib/supabase-server.ts` |
| `EXPO_PUBLIC_RORK_API_BASE_URL` | Base URL for the tRPC client (`lib/trpc.ts`) |

> ⚠️ A `.env` file is currently tracked in this repository. If it contains real keys, rotate them and remove the file from git history — a README change alone does not fix that.

## API surface (client-verified)

The REST client in `lib/api/` calls, among others:

- Auth: `POST /auth/register/`, `/auth/login/`, `/auth/verify-otp/`, `/auth/token/refresh/`, `/auth/password-reset-request/`, `/auth/google/`, profile and change-password endpoints.
- Medications: `/medications/`, `/medications/today/`, `/medications/calendar/`, `/medications/taken/`.
- Health records: `/health-records/`; medical history: `/medical-history/conditions/`, `/surgeries/`, `/allergies/`.
- Emergency contacts: `/emergency-contacts/` (+ `primary/`, `set-primary/`, `stats/`, `bulk-delete/`).
- Health tracking: `/health-tracking/data/`, `/devices/`, `/goals/`, `/insights/`, `/trends/`, `/sync-history/`.
- Notifications and articles: `/notifications/…`, `/articles/…` (featured, search, categories, bookmarked).

Full request/response shapes are documented in [`docs/`](docs/README.md). The tRPC alternative exposes `profile.get/update`, `medications.getAll/add/update/delete`, `healthRecords.getAll/add`, `emergencyContacts.*` and `medicalHistory.*` as protected procedures (`backend/trpc/app-router.ts`).

## Testing

There is no test suite in this repository (no test script in `package.json` and no test files). `bun run lint` is the only automated check configured.

## Design decisions & trade-offs

- **Context + React Query per domain** — each feature (medications, records, history…) owns a provider that gates queries on auth state and token presence, and invalidates caches after mutations. Simple to follow, at the cost of many nested providers in `app/_layout.tsx`.
- **Two backend paths** — a REST/Django API the app actually uses, and a type-safe Hono/tRPC/Supabase stack in-repo. Keeping both documents the exploration, but it doubles the surface to maintain and can confuse contributors about the source of truth.
- **Bundled content** — articles and glossary ship in `constants/`, so reading works offline; the trade-off is content updates require an app release (an articles API client also exists).
- **AsyncStorage for tokens** — convenient and cross-platform, but less secure than platform keychain/keystore storage for health-app credentials.

## Limitations / roadmap

- The Django backend source is not in this repo, so the wired features cannot be run end-to-end from this clone alone.
- The Hono/tRPC/Supabase backend is not connected to any screen yet; pick one backend and remove or finish the other.
- Apple Health / Google Fit sync (`lib/health/`) is TODO stubs; connected-device data depends on the REST API.
- “See a Doctor” cards and parts of the grocery/subscription flows are UI without completed actions/payments.
- Symptom-checker results are an in-app flow, not a validated medical assessment.
- No automated tests; a tracked `.env`, stray `__pycache__`/nested folders, and verbose token logging in `lib/api/client.ts` / `lib/supabase.ts` should be cleaned up before any real-user use.

## Further reading

- [`docs/README.md`](docs/README.md) — external API documentation
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — original architecture notes (describes the tRPC/Supabase path)
- [`SUPABASE_SETUP.md`](SUPABASE_SETUP.md), [`ENV_SETUP.md`](ENV_SETUP.md) — setup notes for the alternative backend
