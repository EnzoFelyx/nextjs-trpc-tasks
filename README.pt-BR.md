# Tasks: Next.js + tRPC

Gerenciador de tarefas pequeno, com leitura no servidor e tipos de ponta a ponta, feito para um teste técnico.

**Português** · [English](README.md)

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![tRPC](https://img.shields.io/badge/tRPC-2596BE?logo=trpc&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white)

| Lista | Nova tarefa |
|:---:|:---:|
| <img src="docs/lista.png" width="400" alt="Lista de tarefas com o aviso de tarefa salva"> | <img src="docs/formulario.png" width="400" alt="Formulário de criar tarefa, com título e descrição"> |

> **Situação:** pronto. O teste pedia a solução *mais simples possível*, então não há biblioteca de interface, gerenciador de estado nem banco: as tarefas ficam na memória do servidor. A interface é em inglês.

## O que faz

- **Criar, listar, editar e apagar** tarefas, com título e descrição opcional.
- **Primeira tela já com dados:** a lista chega pronta do servidor, sem indicador de carregamento.
- **Validação dos dois lados:** resposta imediata no formulário, e o Zod sempre conferindo no servidor.
- **Avisos claros:** mensagens de sucesso e de erro, e uma tela de "Task not found".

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

## Decisões técnicas

### O servidor é a única fonte da verdade

A lista não fica em cache no navegador com `useQuery`. Renderizar de novo no servidor depois de cada mudança traz sempre o dado atual.

**O que pesou:** com `initialData`, o React Query ignoraria o dado novo do servidor sempre que houvesse um cache antigo, e a lista poderia mostrar tarefas desatualizadas depois de salvar.

### Dados em memória, em `globalThis`

As tarefas ficam num `Map` dentro do processo do servidor. No `globalThis`, ele sobrevive às recargas do ambiente de desenvolvimento.

**O que pesou:** os dados somem quando o servidor reinicia, o que é esperado aqui. Trocar por um banco mudaria só o `trpc/router.ts`.

### Limites de tamanho iguais no formulário e no servidor

O título tem até 100 caracteres, e a descrição, até 500. Os limites ficam em `trpc/limits.ts`, para o formulário não importar código do servidor.

**O que pesou:** sem limite, uma única requisição poderia encher a memória do servidor e pesar em toda abertura da página.

### Rolagem infinita fora, de propósito

Era um item opcional. Ela exigiria guardar páginas no navegador, justamente o que o projeto evita.

**O que pesou:** para uma lista em memória, essa complexidade não traz ganho. Se a lista crescesse, eu poria um `cursor` no `task.list`, renderizaria a primeira página no servidor, carregaria as próximas com `useInfiniteQuery` e as invalidaria a cada mudança.

<details>
<summary><b>Decisões menores</b></summary>

- **Next.js 15, e não 16.** O teste pede a v15.
- **`createdAt` como número.** O JSON não tem o tipo `Date`, e um timestamp evita um serializador como o `superjson`.
- **Um formulário para criar e editar.** O mesmo `TaskForm` chama `create` ou `update`, conforme recebeu ou não uma tarefa.
- **Sem envio duplo.** Salvar e apagar ficam desligados até a navegação terminar, e não só durante a requisição.
- **Avisos sem biblioteca.** São elementos simples (`role="status"` e `role="alert"`) que somem depois de 3 segundos. A área tem altura fixa, para a lista não pular.
- **Datas.** Usam um formato fixo (`en-US`) e o fuso do servidor, com `suppressHydrationWarning` no elemento `<time>`.
- **"Task not found" responde HTTP 200.** Um 404 exigiria `notFound()` e mais um arquivo.

</details>

## Como rodar

Precisa do [Node.js](https://nodejs.org/en/) 20 ou superior. Não há variável de ambiente.

```bash
git clone https://github.com/EnzoFelyx/nextjs-trpc-tasks.git
cd nextjs-trpc-tasks
npm install
npm run dev     # http://localhost:3000
npm run build   # build de produção (depois: npm start)
npm run lint    # lint
```

## Stack e estrutura

| Tecnologia | Papel no projeto |
|---|---|
| Next.js 15 (App Router) e TypeScript | Páginas, renderização no servidor e endpoint HTTP |
| tRPC 11 | API tipada entre servidor e navegador |
| TanStack Query | Mudanças (mutations) |
| Zod | Validação da entrada |
| CSS puro | Estilo |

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

<details>
<summary><b>Procedures da API e nomes dos campos</b></summary>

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

</details>

## Limites conhecidos

- Reiniciar o servidor apaga todas as tarefas.
- Os dados são de um processo só: com várias instâncias, cada uma teria as suas tarefas.
- O `npm audit` aponta uma vulnerabilidade no `postcss` que vem dentro do Next.js 15, usado só no build. A correção é o Next.js 16, que o teste não permite.
- Não há testes automáticos.

## Autor

**Enzo Felix**, engenheiro de software com foco em IA

[Portfólio](https://enzofelyx-dev.vercel.app) · [GitHub](https://github.com/EnzoFelyx) · [LinkedIn](https://www.linkedin.com/in/enzofelyx/) · [enzofelyx@gmail.com](mailto:enzofelyx@gmail.com)
