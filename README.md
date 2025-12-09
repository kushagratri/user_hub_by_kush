# UserHub Pro

UserHub Pro is a full‑stack User Management dashboard built with React + TypeScript (Vite) on the frontend and Node.js + Express on the backend. It includes complete CRUD for users, an email notification feature, and an analytics dashboard grouped by region/state/city.

## Quick Start

```powershell
# Install dependencies
npm install

# Start development server
npm run dev

# Open in browser
http://localhost:5000
```

## Setup (Detailed)

Prerequisites
- Node.js 18+ (LTS recommended)
- npm (bundled with Node) or yarn

Install dependencies

```powershell
# from project root
npm install
```

Run in development (Windows PowerShell)

```powershell
# Start dev server (uses Vite + Express)
npm run dev

# If you get "address already in use" on 127.0.0.1:5000, find and stop the process:
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# Then restart:
npm run dev
```

Run in a different port

If you prefer to use a different port, set the `PORT` environment variable before running. In PowerShell you can run:

```powershell
$env:PORT = "5001"; npm run dev
```

Build for production

```powershell
npm run build
npm start
```

Notes on environment variables
- Create a `.env` file if you need to set secrets (e.g., email service keys). The server reads `process.env.PORT` and other env vars.

Troubleshooting
- PostCSS warning on startup: harmless in many dev setups; if you see layout issues, ensure `postcss.config.js` exists and PostCSS plugins are configured.
- Favicon not updating: browsers cache favicons aggressively — use a hard refresh (Ctrl+F5) or clear cache to see updates.
- If `npm run dev` fails with a missing script error, open `package.json` to confirm the `dev` script exists.

## Features
- Create, read, update, delete users
- Send email notifications to users
- Analytics: users by region, state, and city
- Responsive UI with dark/light theme
- Zod validation + TypeScript for runtime & compile-time safety

## Project Structure (high level)
```
/client      -> React + Vite app (components, pages, hooks)
/server      -> Express API (routes, storage)
/shared      -> Shared types & Zod schemas


## Tech
- React 18, TypeScript, Vite
- Express.js, Node.js, TypeScript
- Zod for validation
- Tailwind CSS + Radix UI components
- React Query for server state

## Notes
- Sample data is seeded in `server/storage.ts` (in-memory). Replace with a DB for production.
- Favicon is `client/favicon.svg` (monogram)
- If the dev server reports port in use, stop the existing Node process or change the port.

## Next actions (optional)
- Connect a real database (MySQL/Postgres)
- Add authentication
- Replace in-memory email sender with a real service

```