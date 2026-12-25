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

## Decisões técnicas

### O servidor é a única fonte da verdade

A lista não fica em cache no navegador com `useQuery`. Renderizar de novo no servidor depois de cada mudança traz sempre o dado atual.

**O que pesou:** com `initialData`, o React Query ignoraria o dado novo do servidor sempre que houvesse um cache antigo, e a lista poderia mostrar tarefas desatualizadas depois de salvar.

### Dados em memória, em `globalThis`

As tarefas ficam num `Map` dentro do processo do servidor. No `globalThis`, ele sobrevive às recargas do ambiente de desenvolvimento.

**O que pesou:** os dados somem quando o servidor reinicia, o que é esperado aqui. Trocar por um banco mudaria só o `trpc/router.ts`.

O fluxo completo, as decisões menores, as pastas e as procedures da API estão em [docs/detalhes.md](docs/detalhes.md).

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

## Limites conhecidos

- Reiniciar o servidor apaga todas as tarefas.
- Os dados são de um processo só: com várias instâncias, cada uma teria as suas tarefas.
- O `npm audit` aponta uma vulnerabilidade no `postcss` que vem dentro do Next.js 15, usado só no build. A correção é o Next.js 16, que o teste não permite.
- Não há testes automáticos.

## Autor

**Enzo Felix**, engenheiro de software com foco em IA

[Portfólio](https://enzofelyx-dev.vercel.app) · [GitHub](https://github.com/EnzoFelyx) · [LinkedIn](https://www.linkedin.com/in/enzofelyx/) · [enzofelyx@gmail.com](mailto:enzofelyx@gmail.com)
