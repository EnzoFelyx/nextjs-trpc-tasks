# Detalhes do projeto

Complemento do [README](../README.pt-BR.md). [English](details.md)

## Como funciona

```text
Navegador                         Servidor Next.js (um processo Node)
───────                           ─────────────────────────────────
GET /  ─────────────────────────► app/page.tsx (Server Component)
                                    └─ createCaller().task.list() ──► trpc/router.ts ──► Map em memória
       ◄──── HTML com a lista ───┘

Clique em "Delete" / "Save"
  useMutation ── POST /api/trpc/task.* ──► app/api/trpc/[trpc]/route.ts ──► trpc/router.ts
  se deu certo → router.refresh() / router.push("/") → o servidor renderiza a lista nova
```

- **A leitura acontece no servidor.** As páginas são Server Components que chamam o router do tRPC direto, com `createCaller`, sem uma ida extra pela rede.
- **A escrita vai pelo tRPC, por HTTP.** O navegador usa `useMutation` com o cliente tipado. Depois de cada mudança, o Next.js renderiza a página de novo no servidor.

## Outras decisões

### Limites de tamanho iguais no formulário e no servidor

O título tem até 100 caracteres, e a descrição, até 500. Os limites ficam em `trpc/limits.ts`, para o formulário não importar código do servidor.

**O que pesou:** sem limite, uma única requisição poderia encher a memória do servidor e pesar em toda abertura da página.

### Rolagem infinita fora, de propósito

Era um item opcional. Ela exigiria guardar páginas no navegador, justamente o que o projeto evita.

**O que pesou:** para uma lista em memória, essa complexidade não traz ganho. Se a lista crescesse, eu poria um `cursor` no `task.list`, renderizaria a primeira página no servidor, carregaria as próximas com `useInfiniteQuery` e as invalidaria a cada mudança.

### Decisões menores

- **Next.js 15, e não 16.** O teste pede a v15.
- **`createdAt` como número.** O JSON não tem o tipo `Date`, e um timestamp evita um serializador como o `superjson`.
- **Um formulário para criar e editar.** O mesmo `TaskForm` chama `create` ou `update`, conforme recebeu ou não uma tarefa.
- **Sem envio duplo.** Salvar e apagar ficam desligados até a navegação terminar, e não só durante a requisição.
- **Avisos sem biblioteca.** São elementos simples (`role="status"` e `role="alert"`) que somem depois de 3 segundos. A área tem altura fixa, para a lista não pular.
- **Datas.** Usam um formato fixo (`en-US`) e o fuso do servidor, com `suppressHydrationWarning` no elemento `<time>`.
- **"Task not found" responde HTTP 200.** Um 404 exigiria `notFound()` e mais um arquivo.

## Pastas

```text
app/
  page.tsx                    Lista (/): carrega as tarefas no servidor
  TaskList.tsx                Interface da lista: apagar, com aviso
  tasks/TaskForm.tsx          Formulário único de criar e editar, com validação
  tasks/new/page.tsx          /tasks/new
  tasks/[id]/edit/page.tsx    /tasks/[id]/edit: carrega a tarefa ou mostra "Task not found"
  error.tsx                   Tela de erro quando uma página falha
  api/trpc/[trpc]/route.ts    Endpoint HTTP do tRPC
  layout.tsx, globals.css
trpc/
  router.ts                   Tipo da tarefa, dados em memória, procedures e validação
  client.tsx                  Providers do React Query e do tRPC
  limits.ts                   Limites de tamanho, usados pelo servidor e pelo formulário
```

## Procedures da API e nomes dos campos

| Procedure | Tipo | Entrada | Erros |
|---|---|---|---|
| `task.list` | query | nenhuma | nenhum |
| `task.byId` | query | `{ id }` | `NOT_FOUND` |
| `task.create` | mutation | `{ title, description? }` | `BAD_REQUEST` (validação) |
| `task.update` | mutation | `{ id, title, description? }` | `BAD_REQUEST`, `NOT_FOUND` |
| `task.delete` | mutation | `{ id }` | `NOT_FOUND` |

O teste dá os nomes dos campos em português; o código usa inglês:

| Teste | Código | Observação |
|---|---|---|
| `id` | `id` | `crypto.randomUUID()`, gerado no servidor |
| `titulo` | `title` | obrigatório, sem espaços nas pontas |
| `descricao` | `description` | opcional, sem espaços nas pontas |
| `dataCriacao` | `createdAt` | timestamp Unix em milissegundos |
