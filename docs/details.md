# Project details

Companion to the [README](../README.md). [Português](detalhes.md)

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

## Other decisions

### Length limits shared by the form and the server

A title has up to 100 characters and a description up to 500. The limits live in `trpc/limits.ts`, so the form doesn't import server code.

**The trade-off:** with no limit, a single request could fill the server's memory and weigh down every page load.

### Infinite scroll left out on purpose

It was an optional bonus. It would need pages cached on the client, which is exactly what this project avoids.

**The trade-off:** for an in-memory list, that complexity brings no real benefit. If the list grew, I would add a `cursor` to `task.list`, render the first page on the server, load the next ones with `useInfiniteQuery`, and invalidate them after each mutation.

### Smaller decisions

- **Next.js 15, not 16.** The assessment asks for v15.
- **`createdAt` as a number.** JSON has no `Date` type, and a timestamp avoids adding a serializer such as `superjson`.
- **One form for create and edit.** A single `TaskForm` calls `create` or `update` depending on whether it received a task.
- **No double submits.** Save and Delete stay disabled until the navigation or refresh finishes, not only while the request is pending.
- **Messages without libraries.** They are plain elements (`role="status"` and `role="alert"`) that hide after 3 seconds. The area has a fixed height, so the list doesn't jump.
- **Dates.** They use a fixed locale (`en-US`) and the server's time zone, with `suppressHydrationWarning` on the `<time>` element.
- **"Task not found" returns HTTP 200.** A 404 would need `notFound()` and an extra file.

## Folders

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

## API procedures and field names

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
