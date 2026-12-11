# PDFX (working monorepo)

A prototype of **PDFX**, an offline PDF editor for mobile: no account, no subscription, no upload - you open a PDF on the device, annotate it, and save it back.

This repository is the pnpm workspace from the Replit session where the app was built. It is a prototype, not a released app.

## What is in it

```
artifacts/mobile/          the Expo (React Native) app - the actual PDFX client
artifacts/api-server/      Express 5 API server (Drizzle ORM, Zod validation)
artifacts/mockup-sandbox/  scratch space for UI mockups
lib/api-spec/              OpenAPI spec, the source for generated clients
lib/api-zod/               generated request/response schemas
lib/api-client-react/      generated React Query client
lib/db/                    database schema and client
scripts/                   workspace scripts
```

`replit.md` holds the product and design notes the app was built against: the "Obsidian Pro" dark palette, the screen list, and the planned editing tools.

## Run it

Requires Node 20+ and pnpm 10 (the workspace refuses to install under npm or yarn).

```bash
pnpm install
pnpm run build
```

The mobile artifact's dev script expects Replit environment variables (`REPLIT_DEV_DOMAIN`, `REPL_ID`, `PORT`), so it runs as-is inside Replit. Outside Replit you will need to set those or edit `artifacts/mobile/package.json` to a plain `expo start`.

## What it does not do

- Not published to any store, and the API server has no production deployment here.
- The annotation/editing surface is unfinished - expect placeholders in the mobile app.
- No tests, no CI. It is a build-session snapshot.
