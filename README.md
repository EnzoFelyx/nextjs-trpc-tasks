# Tasks: Next.js + tRPC

A small task manager with server-rendered reads and end-to-end types, built for a technical assessment.

[Português](README.pt-BR.md) · **English**

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![tRPC](https://img.shields.io/badge/tRPC-2596BE?logo=trpc&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white)

| List | New task |
|:---:|:---:|
| <img src="docs/lista.png" width="400" alt="Task list with the Task saved message"> | <img src="docs/formulario.png" width="400" alt="Form to create a task, with title and description"> |

> **Status:** finished. The assessment asked to *solve it in the simplest way possible*, so there is no UI library, no state manager, and no database: tasks live in the server's memory.

## What it does

- **Create, list, edit, and delete** tasks, with a title and an optional description.
- **First render with data:** the list arrives ready from the server, with no loading spinner.
- **Validation on both sides:** instant feedback in the form, and Zod always checking on the server.
- **Clear messages:** success and error notices, and a "Task not found" screen.

## Technical decisions

### The server is the single source of truth

The list is not cached on the client with `useQuery`. Rendering on the server again after each mutation always brings fresh data.

**The trade-off:** with `initialData`, React Query would ignore newer server data whenever an older cache entry existed, and the list could show stale tasks after a save.

### An in-memory store in `globalThis`

Tasks live in a `Map` inside the server process. Keeping it on `globalThis` makes it survive hot reloads in development.

**The trade-off:** the data is lost when the server restarts, which is expected here. Moving to a database would only change `trpc/router.ts`.

The full flow, the smaller decisions, the folders, and the API procedures are in [docs/details.md](docs/details.md).

## Getting started

Requires [Node.js](https://nodejs.org/en/) 20 or higher. No environment variables are needed.

```bash
git clone https://github.com/EnzoFelyx/nextjs-trpc-tasks.git
cd nextjs-trpc-tasks
npm install
npm run dev     # http://localhost:3000
npm run build   # production build (then: npm start)
npm run lint    # lint
```

## Stack and structure

| Technology | Role in the project |
|---|---|
| Next.js 15 (App Router) and TypeScript | Pages, server rendering, and the HTTP endpoint |
| tRPC 11 | Typed API between server and client |
| TanStack Query | Mutations |
| Zod | Input validation |
| Plain CSS | Styling |

## Known limits

- Restarting the server clears all tasks.
- The store belongs to a single process: with several instances, each one would have its own tasks.
- `npm audit` reports a vulnerability in the `postcss` bundled inside Next.js 15, used only at build time. The fix is Next.js 16, which the assessment rules out.
- There are no automated tests.

## Author

**Enzo Felix**, software engineer focused on AI

[Portfolio](https://enzofelyx-dev.vercel.app) · [GitHub](https://github.com/EnzoFelyx) · [LinkedIn](https://www.linkedin.com/in/enzofelyx/) · [enzofelyx@gmail.com](mailto:enzofelyx@gmail.com)
