# Contribuir

Para quem mantém o claude-kit. O repositório não tem aplicação nem build: é conteúdo (markdown e JSON) mais o `ai-sync`, um script Node sem dependências de execução. As orientações de agentes para este repositório estão em `.claude/CLAUDE.md`.

## Estrutura

| Pasta ou arquivo | Conteúdo |
| --- | --- |
| `catalog.json` | Registra cada agente, regra, skill e modelo de configuração com `path`, `applies` e `description`, e as `stacks` com a regra de detecção. É o único lugar de registro. |
| `agents/`, `rules/`, `skills/` | O que vale para qualquer projeto (uma pasta por skill, com `SKILL.md`). |
| `stacks/<stack>/` | O que vale só para uma stack, com `agents/`, `rules/` e `skills/`. |
| `templates/` | Modelos de configuração do Claude: `settings.base.json` e `settings.hooks.json`. |
| `profiles/` | Perfis manuais, escolhidos com `--profile`. |
| `bin/ai-sync.js` | O comando. |
| `lint/` | O oxlint (análise automática do código) com a regra de nunca escrever comentários, e a checagem do formato do conteúdo. |
| `tests/` | Testes do `ai-sync`, do formato do conteúdo e das automações. |
| `.changeset/` | Notas de mudança (uma por pull request) e a configuração da ferramenta de versões. |
| `scripts/` | Scripts das automações de versão e publicação. |
| `.githooks/` | O hook de commit (veja abaixo). |
| `.github/workflows/` | CI, checagem da nota de mudança, pull request de versão, release e agente de issues. |
| `.github/issue-agent/` | Scripts e instruções do agente de issues. |
| `.claude/` | O próprio claude-kit aplicado aqui com o perfil `tooling`. Gerado: nunca edite à mão, exceto `.claude/CLAUDE.md`. |

O campo `applies` de cada item do catálogo diz a que projetos ele serve: `["all"]` para qualquer projeto ou uma lista de stacks, como `["react"]`.

## Adicionar um item

1. Crie o arquivo: `agents/nome.md` (com o cabeçalho `name`, `description`, `model`), `rules/nome.md` ou `skills/nome/SKILL.md`. Se for só de uma stack, use `stacks/<stack>/...`. O nome do arquivo de agente é igual ao campo `name`.
2. Registre em `catalog.json`, no grupo certo, com `path`, `applies` e `description`.
3. Rode o `ai-sync`: com `applies: ["all"]` ou uma stack detectada, o item é aplicado sozinho. Para um perfil manual receber o item, inclua o nome em `profiles/*.json`.
4. Se for um agente que a orchestrator pode chamar, inclua o nome na lista de agentes de `skills/team-setup/SKILL.md`.

Um modelo de configuração fica em `templates/settings.nome.json` e é registrado no grupo `settings`. Uma stack nova entra em `stacks` no `catalog.json` com `detect.dependencies` (nomes de pacotes do `package.json` ou `composer.json`). Toda stack citada em `applies` precisa existir em `stacks`. Ao criar ou renomear um papel, atualize também os perfis, a lista de agentes da `team-setup`, o README e a lista do `.claude/CLAUDE.md`.

## Verificar uma mudança

Instale as dependências uma vez com `npm ci`.

| Comando | O que confere |
| --- | --- |
| `npm test` | Testes do `ai-sync`, do catálogo, dos perfis, do conteúdo e das automações. Trabalham só em pastas temporárias. |
| `npm run lint` | O oxlint (análise automática do código), com a regra de nunca escrever comentários, e a checagem do formato de agentes, regras, skills, perfis e JSON. |
| `node bin/ai-sync.js --check` | Consistência do catálogo e dos perfis. |
| `npm pack --dry-run` | O que o pacote leva para o npm (só o que o `ai-sync` usa). |
| `npm run sync` | Aplica o claude-kit neste repositório e atualiza o `.claude/`. |

O GitHub roda o lint, os testes e o Actionlint (que confere os arquivos de workflow) em todo pull request. Toda mudança de comportamento do `ai-sync` ou de formato do conteúdo precisa de teste, e o `ai-sync` nunca pode apagar nem sobrescrever arquivo do usuário.

O fluxo de versão e publicação, do pull request com nota até o npm, está em [Versão e publicação](Versao-e-publicacao), e a nota de mudança em [Nota de mudança e regra de versão](Nota-de-mudanca-e-regra-de-versao).

## Hook de commit

Este repositório mantém o `.claude/` gerado a partir das fontes. O hook `.githooks/pre-commit` faz isso a cada commit, e o `.githooks/check-sync.js` confere o resultado.

### Como é ligado

O `npm ci` roda o script `prepare`, que aponta o `core.hooksPath` do git para `.githooks`. Sem `npm ci`, o hook não existe na sua cópia.

### O que ele faz

1. Roda `npm run sync`, que aplica o perfil `tooling` neste repositório. Se o sync falha, recusa o commit e manda rodar `npm run sync` para ver o erro.
2. Confere se os arquivos gerados (`.claude/agents`, `.claude/rules`, `.claude/skills`, `.claude/settings.json` e `.claude/claude-kit.lock.json`) batem com o que as fontes produzem. O `.claude/CLAUDE.md` não é gerado e não entra.
3. O que acontece depois depende do tipo de commit:

| Tipo de commit | Comportamento |
| --- | --- |
| Sem caminhos (`git commit -m "..."`) | O hook compara a pasta com o resultado esperado e já inclui os gerados no commit. |
| Por caminhos (`git commit -m "..." -- a b`) | O hook compara o que está no stage (a área dos arquivos já separados para o commit) com o que o sync geraria a partir dele. Se não bater, recusa e lista os arquivos fora de sincronia. |

### Quando ele recusa

- Os gerados não batem com as fontes do commit: rode `npm run sync`, inclua os gerados nos caminhos do commit e commite de novo. Se outro agente tem fontes alteradas e não commitadas na pasta, os gerados refletem o trabalho dele: espere ele commitar ou use uma worktree isolada (uma cópia de trabalho extra do repositório, em outra pasta e com a própria branch).
- O sync falhou a partir do que está no stage: confira o `catalog.json`, os perfis e as fontes preparados para o commit, corrija e prepare de novo.
- O último commit já está fora de sincronia: até o commit que não toca fonte é recusado, com a mensagem de como corrigir (rode `npm run sync` e commite os gerados que mudaram, pelos caminhos exatos).
- O último commit tem fontes inválidas: corrija-as e commite a correção antes.

### Se o hook não rodou

Commit com `--no-verify` ou sem `npm ci` pula o hook. Rode `npm run sync` e commite o `.claude/` junto. O teste de sincronização do CI reprova a cópia desatualizada.
