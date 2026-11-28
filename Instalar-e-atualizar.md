# Instalar e atualizar

O passo a passo de instalação e as opções do comando estão no [README](https://github.com/felipe-sant/claude-kit#readme). Aqui está o que acontece por baixo.

## Voltar a uma versão anterior

Instale a versão desejada, por exemplo `@felipe-sant/claude-kit@1.0.0`, e rode o `ai-sync`. Versione o `package.json` e o `package-lock.json` para o repositório declarar qual versão do time usa.

## Outra pasta

O `ai-sync` aceita um caminho no lugar do repositório atual: `npx ai-sync /caminho/do/repo`. Se a pasta não existir, ele avisa e não copia nada.

## O que é aplicado

Sem `--profile`, o `ai-sync` detecta as stacks do projeto e aplica o que vale para qualquer projeto mais o que é das stacks detectadas. Ao final, mostra as stacks detectadas e o que foi criado, atualizado, removido e deixado como estava.

| Stack | Detectada por (dependência) |
| --- | --- |
| React | `react` |
| NestJS | `@nestjs/core` |
| Laravel | `laravel/framework` |
| AdonisJS | `@adonisjs/core` |
| TypeScript | `typescript` |
| Tradução (i18n) | uma biblioteca de tradução, como `i18next`, `react-i18next`, `next-intl`, `vue-i18n` ou `laravel-lang/lang` (a lista completa está no `catalog.json`) |
| Vitest | `vitest` |
| Testing Library | qualquer pacote `@testing-library/*` listado no catálogo (React, Vue, Angular, Svelte, Preact, React Native e o núcleo) |
| Playwright | `@playwright/test` ou `playwright` |
| Redux Toolkit | `@reduxjs/toolkit` |

- A detecção lê o `package.json` e o `composer.json` na raiz e nas pastas de primeiro nível. Ficam de fora as pastas ocultas, `node_modules`, `vendor`, `dist`, `build` e `coverage`. Conta tanto `dependencies` quanto `devDependencies` (e `require` e `require-dev` no Composer).
- Um repositório com painel e API reconhece as duas stacks.
- Se nada for reconhecido, o `ai-sync` aplica só o que vale para qualquer projeto e avisa.
- As regras e as skills de uma stack não chegam a projetos de outra. Uma skill pode valer para mais de uma stack: a de testes de unidade e de componente chega com Vitest ou com Testing Library.

## Arquivos auxiliares

Além dos arquivos do time, o `ai-sync`:

- libera, em `.claude/settings.local.json`, a pasta de worktrees das tarefas (`<repositório>-worktrees`, ao lado do repositório; uma worktree é uma cópia de trabalho extra do repositório, em outra pasta e com a própria branch);
- mantém `.claude/team-memory/` e `.claude/settings.local.json` fora do git, acrescentando-os ao `.gitignore` se faltarem.
