# Regras e skills

## Regras

Ficam em `.claude/rules/` e o Claude Code as carrega sozinho. Cada uma diz no início quando vale. As regras de stack têm `paths` no cabeçalho, então só são carregadas ao mexer em arquivos da stack.

### Gerais (9)

| Regra | O que define |
| --- | --- |
| `commit-standard` | Tipos de alteração com ícone e o padrão de branches e commits. |
| `code-standard` | Estilo de código, incluindo nunca escrever comentários. |
| `testing-standard` | Testes primeiro (TDD), teste para cada bug e nunca alterar teste só para passar. |
| `security-standard` | Segredos, validação de entrada, acesso, senhas e dependências novas. |
| `review-standard` | Como preparar e como fazer uma revisão de código. |
| `git-standard` | Git com vários agentes na mesma worktree: só os próprios arquivos, por caminho exato, e como reescrever o histórico sem `git rebase -i`. |
| `feedback-standard` | Problema nas instruções do próprio time vira issue no `felipe-sant/claude-kit`: os agentes relatam à orchestrator, que procura duplicata e abre a issue sem código nem dado do projeto, porque o repositório é público. |
| `pull-request-standard` | Descrição do pull request com "O que muda", "Como foi verificado" e "Observações", e comentários simples e sobre o código. |
| `issue-standard` | Título em frase simples, as seções da issue de bug e da de funcionalidade, as etiquetas `bug` e `enhancement`, e nunca definir tamanho nem prioridade. |

### Por stack (10)

| Stack | Regras |
| --- | --- |
| React | `react-standard`, `react-organization-standard`, `style-standard`, `frontend-testing-standard`, `accessibility-standard` |
| NestJS | `nestjs-standard` |
| Laravel | `laravel-standard` |
| AdonisJS | `adonisjs-standard` |
| TypeScript | `typescript-standard` |
| Tradução (i18n) | `i18n-standard` |

## Skills

Ficam em `.claude/skills/<nome>/SKILL.md`. O Claude as usa sozinho quando o pedido combina com a descrição, ou você as chama por `/nome`.

### Gerais (7)

| Skill | O que faz |
| --- | --- |
| `team-setup` | Transforma a sessão na orchestrator. |
| `commit-message` | Cria o commit no padrão do projeto, dividindo mudanças que misturam propósitos. |
| `create-pull-request` | Roda lint e testes, faz o push (com sua confirmação) e abre o pull request com título no padrão e descrição clara. |
| `code-review` | Revisa uma mudança e entrega achados que bloqueiam ou são sugestões, sem alterar o código. |
| `bug-investigation` | Acha a causa com evidências e propõe a correção e o teste, sem aplicar. |
| `tdd` | Ensina o ciclo de TDD e a prova de que os testes falham quando o comportamento quebra. |
| `documentation` | Escreve e atualiza a documentação a partir do que o código faz. |

### Por stack (8)

| Stack | Skills |
| --- | --- |
| React | `react-component` (componente com teste primeiro), `accessibility-audit` (auditoria de acessibilidade de uma tela), `exploratory-qa` (roteiro de teste exploratório de uma tela) |
| NestJS | `nestjs-module` |
| Playwright | `playwright-e2e` (testes de ponta a ponta, com acessibilidade em cada tela) |
| Vitest ou Testing Library | `unit-component-testing` (testes de unidade, de hook e de componente) |
| Redux Toolkit | `redux-slice` (fatia de estado) e `rtk-query-endpoint` (chamada de API com RTK Query) |
