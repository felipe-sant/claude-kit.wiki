# Perfis

Sem `--profile`, quem decide o que instalar é a detecção de stacks (veja [Instalar e atualizar](Instalar-e-atualizar)). Um perfil troca essa detecção por uma lista fixa, escrita em `profiles/<nome>.json` e escolhida com `--profile <nome>`.

## O que um perfil traz

Cada perfil lista quatro grupos: agentes, regras, skills e modelos de configuração. Todos levam as mesmas nove regras gerais, as sete skills gerais, a configuração base e os ganchos de proteção. O que muda é o conjunto de agentes e, nos perfis `default` e `frontend`, o conteúdo de frontend (veja abaixo):

| Agente | default | frontend | backend | tooling |
| --- | :-: | :-: | :-: | :-: |
| `product-owner`, `sdd`, `executor`, `reviewer`, `qa` | sim | sim | sim | sim |
| `dev-doc` | sim | sim | sim | sim |
| `dev-frontend` | sim | sim | não | não |
| `dev-backend` | sim | não | sim | sim |
| `dev-devops` | sim | não | sim | sim |
| `dev-database` | sim | não | sim | não |
| `dev-fullstack` | sim | sim | sim | não |
| `dev-mobile` | sim | não | não | não |
| `designer` | sim | sim | não | não |

Total de agentes: 13 no `default`, 9 no `frontend`, 10 no `backend` e 8 no `tooling`.

## Conteúdo de frontend nos perfis

Os perfis `default` e `frontend` levam, além do conteúdo geral, cinco regras de React (`react-standard`, `react-organization-standard`, `style-standard`, `frontend-testing-standard` e `accessibility-standard`) e três skills de React (`react-component`, `accessibility-audit` e `exploratory-qa`). Os perfis `backend` e `tooling` não levam nenhuma delas.

## O que um perfil não traz

As demais regras e skills de stack (como as de TypeScript, tradução, Vitest, Playwright, Redux Toolkit, NestJS e Laravel) não entram por perfil: elas só chegam pela detecção. Quem precisa delas deve rodar o `ai-sync` sem `--profile`.

## Quando usar cada um

- Repositório sem stack detectável, como ferramentas, scripts, CLIs e conteúdo (o próprio claude-kit), usa `--profile tooling`: nenhum perfil traz tela nem banco ali.
- Os perfis `frontend` e `backend` servem a quem quer um time menor que o completo.
- O perfil precisa existir: com um nome desconhecido o `ai-sync` lista os disponíveis e não copia nada.

O `node bin/ai-sync.js --check` confere que todo item citado em um perfil está no catálogo.
