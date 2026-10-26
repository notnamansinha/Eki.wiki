# Getting started

The [full getting-started guide](https://github.com/notnamansinha/Eki/blob/main/docs/GETTING_STARTED.md) covers prerequisites, Firebase setup, role workflows, initial data and the ride lifecycle. Use it alongside the [configuration reference](https://github.com/notnamansinha/Eki/blob/main/docs/CONFIGURATION.md).

## Prerequisites

- Node.js 24, npm and Git.
- A dedicated development Firebase project and Firebase Admin credentials for backend development.
- Google Maps browser and server keys for maps and route geometry.
- Java 21 for Firebase rule tests; PlatformIO for firmware work.

## Run locally

```powershell
npm ci
Copy-Item backend/.env.example backend/.env
Copy-Item frontend/env.production.example frontend/.env.local
```

Edit the ignored environment files as described in [Configuration](https://github.com/notnamansinha/Eki/blob/main/docs/CONFIGURATION.md). For the backend, change the copied template to `NODE_ENV=development`, `PORT=4000` and `CORS_ORIGIN=http://localhost:3000`; keep scheduled retention disabled locally. For the frontend, set `NEXT_PUBLIC_BACKEND_URL=http://localhost:4000` and matching Firebase and Maps values. Configure Firebase Auth and trusted role claims before signing in.

```powershell
npm run dev
```

Visit `http://localhost:3000`; check `http://localhost:4000/health`. A `503` means the backend is running with degraded dependencies. Follow the full guide to create routes, buses, profiles and assignments. Phones and ESP32 trackers need a reachable HTTPS backend origin rather than their own `localhost`; see [local testing](https://github.com/notnamansinha/Eki/blob/main/docs/operations/LOCAL_TESTING.md).

## Verify changes

```powershell
npm run verify
```

See the [test strategy](https://github.com/notnamansinha/Eki/blob/main/docs/testing/TEST_STRATEGY.md) for rule, browser and firmware checks when those areas change.
