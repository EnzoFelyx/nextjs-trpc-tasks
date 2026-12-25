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

## How it works

```text
Browser                           Next.js server (one Node process)
───────                           ─────────────────────────────────
GET /  ─────────────────────────► app/page.tsx (Server Component)
                                    └─ createCaller().task.list() ──► trpc/router.ts ──► in-memory Map
       ◄──── HTML with the list ───┘

Click "Delete" / "Save"
  useMutation ── POST /api/trpc/task.* ──► app/api/trpc/[trpc]/route.ts ──► trpc/router.ts
  on success → router.refresh() / router.push("/") → the server renders the fresh list
```

- **Reads happen on the server.** The pages are Server Components that call the tRPC router directly with `createCaller`, with no extra HTTP round trip.
- **Writes go through tRPC over HTTP.** The client uses `useMutation` with the typed client. After a mutation, Next.js renders the page again on the server.

## Technical decisions

### The server is the single source of truth

The list is not cached on the client with `useQuery`. Rendering on the server again after each mutation always brings fresh data.

**The trade-off:** with `initialData`, React Query would ignore newer server data whenever an older cache entry existed, and the list could show stale tasks after a save.

### An in-memory store in `globalThis`

Tasks live in a `Map` inside the server process. Keeping it on `globalThis` makes it survive hot reloads in development.

**The trade-off:** the data is lost when the server restarts, which is expected here. Moving to a database would only change `trpc/router.ts`.

### Length limits shared by the form and the server

A title has up to 100 characters and a description up to 500. The limits live in `trpc/limits.ts`, so the form doesn't import server code.

**The trade-off:** with no limit, a single request could fill the server's memory and weigh down every page load.

### Infinite scroll left out on purpose

It was an optional bonus. It would need pages cached on the client, which is exactly what this project avoids.

**The trade-off:** for an in-memory list, that complexity brings no real benefit. If the list grew, I would add a `cursor` to `task.list`, render the first page on the server, load the next ones with `useInfiniteQuery`, and invalidate them after each mutation.

<details>
<summary><b>Smaller decisions</b></summary>

- **Next.js 15, not 16.** The assessment asks for v15.
- **`createdAt` as a number.** JSON has no `Date` type, and a timestamp avoids adding a serializer such as `superjson`.
- **One form for create and edit.** A single `TaskForm` calls `create` or `update` depending on whether it received a task.
- **No double submits.** Save and Delete stay disabled until the navigation or refresh finishes, not only while the request is pending.
- **Messages without libraries.** They are plain elements (`role="status"` and `role="alert"`) that hide after 3 seconds. The area has a fixed height, so the list doesn't jump.
- **Dates.** They use a fixed locale (`en-US`) and the server's time zone, with `suppressHydrationWarning` on the `<time>` element.
- **"Task not found" returns HTTP 200.** A 404 would need `notFound()` and an extra file.

</details>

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

```text
app/
  page.tsx                    List page (/): loads tasks on the server
  TaskList.tsx                List UI: delete with feedback message
  tasks/TaskForm.tsx          Single form for create and edit, with client-side validation
  tasks/new/page.tsx          /tasks/new
  tasks/[id]/edit/page.tsx    /tasks/[id]/edit: loads the task or shows "Task not found"
  error.tsx                   Error screen when a page fails to render
  api/trpc/[trpc]/route.ts    tRPC HTTP endpoint
  layout.tsx, globals.css
trpc/
  router.ts                   Task type, in-memory store, procedures, validation
  client.tsx                  React Query + tRPC providers for client components
  limits.ts                   Length limits shared by server and form
```

<details>
<summary><b>API procedures and field names</b></summary>

| Procedure | Type | Input | Errors |
|---|---|---|---|
| `task.list` | query | none | none |
| `task.byId` | query | `{ id }` | `NOT_FOUND` |
| `task.create` | mutation | `{ title, description? }` | `BAD_REQUEST` (validation) |
| `task.update` | mutation | `{ id, title, description? }` | `BAD_REQUEST`, `NOT_FOUND` |
| `task.delete` | mutation | `{ id }` | `NOT_FOUND` |

The assessment names the fields in Portuguese; the code uses English:

| Assessment | Code | Notes |
|---|---|---|
| `id` | `id` | `crypto.randomUUID()`, generated on the server |
| `titulo` | `title` | required, trimmed |
| `descricao` | `description` | optional, trimmed |
| `dataCriacao` | `createdAt` | Unix timestamp in milliseconds |

</details>

## Known limits

- Restarting the server clears all tasks.
- The store belongs to a single process: with several instances, each one would have its own tasks.
- `npm audit` reports a vulnerability in the `postcss` bundled inside Next.js 15, used only at build time. The fix is Next.js 16, which the assessment rules out.
- There are no automated tests.

## Author

**Enzo Felix**, software engineer focused on AI

[Portfolio](https://enzofelyx-dev.vercel.app) · [GitHub](https://github.com/EnzoFelyx) · [LinkedIn](https://www.linkedin.com/in/enzofelyx/) · [enzofelyx@gmail.com](mailto:enzofelyx@gmail.com)
