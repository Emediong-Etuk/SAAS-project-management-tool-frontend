# SaaS Project Management Tool: Website

**The website for a project management app where each company has its own workspace.**

This is the Next.js frontend. The backend is in [SAAS-Project-Management-Tool](https://github.com/Emediong-Etuk/SAAS-Project-Management-Tool), and this site needs it running to work.

## What's built so far

| Area | Status |
| --- | --- |
| Sign-up, email code, login, logout and password reset | Built |
| Google and GitHub sign-in | Built |
| Creating a workspace | Built |
| Dashboard | Built |
| Projects, tasks, members, meetings, account and admin pages | Placeholders. The routes exist, but the screens don't yet |

The functions that call the API for these remaining areas are already written in [`lib/api.ts`](lib/api.ts). More project screens are being built on the [`feature/projects`](https://github.com/Emediong-Etuk/SAAS-project-management-tool-frontend/tree/feature/projects) branch.

## Built with

- Next.js 16 and React 19, with TypeScript
- Tailwind CSS 4
- TanStack Query for loading and refreshing data

## How it was built

**1. The map of the app.** Every page was given a route at the start. Folders in brackets separate the sign-in pages, `(auth)`, from the app itself, `(app)`. Workspace pages sit under `[tenantId]`, so the address always says which company you are in.

**2. One file for the API.** Every request goes through a helper in [`lib/api.ts`](lib/api.ts), which adds the sign-in token and handles errors. The expected responses are described in [`lib/dto.ts`](lib/dto.ts).

**3. Sign-in first.** Accounts, email codes and login came first, then the dashboard and logout. For Google and GitHub, the backend handles the sign-in and sends the user back to `/oauth-callback`.

**4. Hooks for data.** [`hooks/useProjects.ts`](hooks/useProjects.ts) wraps the project requests. When a project is added or deleted, the list refreshes by itself.

**5. Feature branches.** Each new feature is built on its own branch and merged into `dev`.

## Run it yourself

You need Node.js 20.9 or later, and the [backend](https://github.com/Emediong-Etuk/SAAS-Project-Management-Tool) running.

```bash
git clone https://github.com/Emediong-Etuk/SAAS-project-management-tool-frontend.git
cd SAAS-project-management-tool-frontend
npm install
```

Create a file named `.env.local` with the address of the API:

```bash
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

Then start the site and open http://localhost:3000:

```bash
npm run dev
```

## Project layout

```
app/(auth)/      Sign-in pages
app/(app)/       Dashboard and workspace pages
lib/api.ts       Every request to the backend
lib/auth.ts      Saves and clears the session
hooks/           Data hooks
types/           Shared types
```
