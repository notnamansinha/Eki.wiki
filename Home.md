# Eki Wiki

Eki is a campus bus-tracking system. Passengers can find a bus, choose a destination, join a ride and follow its progress. Drivers operate assigned rides; administrators manage routes, buses, devices and service operations.

An ESP32 and NEO-M8N GNSS receiver send authenticated telemetry to the Express backend. Firebase Realtime Database supplies live state, Firestore stores configuration and ride records, and a Next.js progressive web app serves passengers and operators.

## Start here

| I want to… | Open |
|---|---|
| Run Eki locally | [Getting started](Getting-Started) |
| Understand the system | [Architecture](Architecture) |
| Find a guide for my role or component | [Guides](Guides) |
| Prepare testing, a demo or deployment | [Operations](Operations) |
| Contribute or report a problem | [Contributing](Contributing) |

## Quick local setup

Use Node.js 24, npm, Git and a **separate development Firebase project**. From the repository root:

```powershell
npm ci
Copy-Item backend/.env.example backend/.env
Copy-Item frontend/env.production.example frontend/.env.local
```

Set `NODE_ENV=development`, `PORT=4000`, `CORS_ORIGIN=http://localhost:3000` and the development Firebase credentials in `backend/.env`. Set the matching Firebase and Maps values plus `NEXT_PUBLIC_BACKEND_URL=http://localhost:4000` in `frontend/.env.local`. The copied backend template uses production mode; edit it before starting.

```powershell
npm run dev
```

Open `http://localhost:3000`. The backend health endpoint is `http://localhost:4000/health`. See [Getting started](Getting-Started) for role claims, initial data and hardware provisioning.

## Source of truth

The [repository documentation index](https://github.com/notnamansinha/Eki/blob/main/docs/index/README.md) points to maintained contracts, runbooks and evidence. Wiki pages are short navigation guides; follow the linked repository documents for current details. Check the document's revision and date when using operational or test evidence.
