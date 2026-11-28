# Configuração base do Claude

O `ai-sync` entrega dois modelos de configuração, registrados no grupo `settings` do catálogo e aplicados a todos os projetos:

| Modelo | Arquivo | O que traz |
| --- | --- | --- |
| `base` | `templates/settings.base.json` | Esforço e preferências gerais. |
| `hooks` | `templates/settings.hooks.json` | Os ganchos de proteção, descritos no [README](https://github.com/felipe-sant/claude-kit#ganchos-de-proteção). |

## Modelo base

| Chave | Valor | Para quê |
| --- | --- | --- |
| `effortLevel` | `medium` | Esforço econômico por padrão. |
| `env.CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY` | `1` | Sem a pesquisa de satisfação no meio do trabalho. |

## Como o modelo é mesclado

- Sem `.claude/settings.json`, o arquivo é criado com os modelos.
- Com o arquivo, só o que falta é acrescentado. O que você definiu nunca muda, e o que difere do recomendado aparece em "Sugerido e não aplicado". Listas existentes ficam como estão, com a exceção dos ganchos, descrita abaixo.
- O que você apagar depois não volta, e um `settings.json` apagado não é recriado: o registro do que foi acrescentado fica no `claude-kit.lock.json`.
- Um arquivo com JSON inválido não é tocado, e o `ai-sync` avisa.
- Tirar uma chave do modelo não a remove de quem já a recebeu: apague-a à mão.
- Se o registro for apagado e recriado, as configurações iguais às do modelo passam a constar como aplicadas pelo kit (veja [Sincronização segura e registro](Sincronizacao-segura-e-registro)).

## Como os ganchos são mesclados

Os ganchos (`hooks`) são listas por evento, e a mesclagem acrescenta os do kit às listas que o projeto já tem:

- Um gancho do kit que já está na lista, igual, não é duplicado.
- Um gancho que o kit já aplicou antes e que você apagou não volta.
- Se o kit trocou a versão de um gancho que ele mesmo instalou e você não o editou, o `ai-sync` troca a antiga pela nova. Se você o editou, ele só sugere a nova versão em "Sugerido e não aplicado".
- Se o campo `hooks` ou a lista de um evento não tem o formato esperado, nada é alterado e tudo vira sugestão.
- Os ganchos que você criou nunca são tocados.

## O que o modelo não faz

- Não concede permissões amplas (a checagem do formato do conteúdo, que roda dentro do `npm run lint`, reprova modelo que conceda) e não define `model`.
- A única permissão nova, a da pasta de worktrees, vai para o `.claude/settings.local.json`, que fica fora do git.
- O recurso de time de agentes também só é gravado no `.claude/settings.local.json`, e só quando você pede (veja [Subagentes ou time de agentes](Subagentes-ou-time-de-agentes)).
