<div align="center">

<img src=".github/logo.png" width="120" alt="Raphael">

# raphael-web

**The web applications of Raphael: the booking portal of the clinics and the public ETA page.**

![Next.js 16](https://img.shields.io/badge/Next.js-16-000000)
![React 19](https://img.shields.io/badge/React-19-61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6)

**English** · [Español](README.es.md)

</div>

## About

Raphael is a non-emergency medical transportation (NEMT) platform. This monorepo has the part that is used from a browser.

| Application | What it is | Status |
|---|---|---|
| `apps/booking` | Portal where clinics book and follow their patients' rides, and external companies see the ones they are given | In use |
| `apps/eta` | Public page with the arrival time of a vehicle, exported as static files | Proof of concept |
| `libs/api-client` | Types generated from the API's description | — |

## The booking portal

- Rides one by one, return trips and will calls.
- Status, position of the vehicle and arrival time, live.
- Notifications, export to CSV, and users and catalog for each clinic.
- English and Spanish, light and dark.

The browser never talks to the API: the portal's own server does, and keeps the session in an encrypted cookie.

## Getting started

You need [Node.js](https://nodejs.org) 22 or later and [pnpm](https://pnpm.io) 12.

```bash
pnpm install
cp apps/booking/.env.example apps/booking/.env.local
pnpm dev:booking
```

Fill in `.env.local` first: it explains each value. The portal opens at `http://localhost:3000`.

## Checks

```bash
pnpm --filter booking typecheck
pnpm --filter booking lint
pnpm --filter booking test
pnpm --filter booking build
```

## API types

```bash
pnpm --filter @raphael/api-client fetch-spec
pnpm api:types
```

The first downloads the API's description and the second writes `libs/api-client/src/schema.d.ts`.
