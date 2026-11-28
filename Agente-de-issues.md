# Agente de issues

Duas automações do GitHub Actions, só deste repositório (o `ai-sync` não as leva para outros): a Issue Size Set define o tamanho das issues, e a Issue Claude Agent resolve a issue pequena e abre o pull request.

## Quem é tratado

Só issues abertas por dono, membro ou colaborador do repositório. As automações leem só o título, o corpo, as etiquetas e os comentários dessas pessoas, e tratam o texto como descrição do problema, nunca como ordem.

## Tamanhos

| Etiqueta | Significado |
| --- | --- |
| `Size: P` | Tarefa pequena e clara, que a Issue Claude Agent resolve sozinha, incluindo ajustes pequenos nas regras, nos agentes e nas skills. É a única que vira pull request. |
| `Size: M` | Precisa da atenção do dono do repositório. |
| `Size: G` | Grande migração ou mudança que envolve o fluxo inteiro do repositório. |

- Na dúvida entre P e M, é M.
- Mudar automações, workflows, permissões ou segredos, apagar arquivo e qualquer mudança major pela regra de versão são sempre M.
- As issues M e G ficam só com o tamanho e o comentário da classificação.

## Issue Size Set

Põe uma etiqueta de tamanho e um comentário com o motivo, que começa com "Tamanho definido pelo agente de issues".

- Roda quando uma issue é aberta ou reaberta, todo dia às 02:28 de Brasília (05:28 UTC) e à mão.
- Cada varredura classifica até 10 issues, das mais antigas, que ainda não têm etiqueta de tamanho nem comentário de classificação. Issue com responsável ou com pull request ligado fica de fora.
- Nunca altera arquivo, nunca cria branch, commit ou pull request, e nunca define prioridade, responsável nem outra etiqueta.
- Ao terminar, se há uma issue P esperando na fila, dispara a Issue Claude Agent.

## Issue Claude Agent

Resolve uma issue P no padrão de branch, commit e descrição do time.

- Roda encadeada pela Issue Size Set, todo dia às 02:47 de Brasília (05:47 UTC) e à mão. Cada execução trata uma única issue: a P mais antiga que puder ser tratada.
- As duas automações nunca rodam ao mesmo tempo (compartilham o mesmo grupo de execução).
- Está na fila a issue com `Size: P`, sem responsável, sem pull request ligado (nem fechado), sem branch própria (`<tipo>/<número>-...`) e sem dependência aberta.
- O agente segue o fluxo do time sem montar time e sem pedir aprovação, com a especificação dispensada. Grava a nota de mudança pela regra de versão (patch, minor ou vazia), roda o lint (análise automática do código), os testes e `--check` (conferência do catálogo) e só então envia a branch.
- O agente nunca abre o pull request nem faz merge. Um passo próprio da automação, depois do agente, confere a branch, o tamanho, a descrição (as três seções do `pull-request-standard`) e a nota de mudança, monta o título, liga o `Closes #n` e acrescenta a linha "Aberto pelo agente de issues.".
- Esse passo abre o pull request com o aplicativo do GitHub (ou com o segredo de reserva), e por isso o CI roda nele. Os nomes dos segredos estão em [Passos do dono do repositório](Passos-do-dono).
- Se o agente percebe que a mudança é major ou maior do que parecia, ele para, explica na issue e troca P por M, sem deixar pull request.
- Nunca faz merge, nunca envia nada direto para a `main`, nunca define prioridade e nunca edita à mão o `.claude/`, exceto o `.claude/CLAUDE.md`.

## Dependência entre issues

Se o corpo da issue diz "depende de #n" (também "do" e "da", e várias issues na mesma frase) e a issue #n está aberta, a issue espera fora da fila. Só o corpo conta: citações em código, de outro repositório, da própria issue ou de pull request são ignoradas.

## Acompanhamento

- A automação comenta na issue que o agente começou e, no fim, edita esse comentário com o link do pull request ou com o motivo de não ter aberto (limite de uso do Claude atingido, falha, comandos barrados e assim por diante).
- Se o próprio agente comentou na issue sem abrir pull request, o comentário de acompanhamento é apagado para ficar só o dele.
- A saída completa do agente fica como artefato `saida-do-agente` da execução por 7 dias, com os segredos trocados por `***`.
- Se a execução termina com branch enviada e sem pull request, a automação apaga a branch para a issue voltar à fila.
- Cada execução termina com uma conferência que falha de forma visível se algo saiu do permitido: a `main` ou outra branch perdeu commits, houve mais de um pull request novo, as etiquetas ou os comentários de classificação mudaram, ou a execução terminou sem pull request e sem comentário.

## Pull request do agente fechado sem merge

A issue não volta sozinha para a fila, porque o pull request fechado continua ligado a ela. Para liberar:

1. Apague a linha `Closes #<número>` da descrição do pull request (ou desligue-o em "Development" na issue).
2. Apague a branch do agente, se ainda existir.
3. Confira que a issue está com `Size: P` e sem responsável.

Se continuar fora da fila, abra uma issue nova.

## Disparo à mão

Em Actions, escolha "Issue Size Set" ou "Issue Claude Agent" e clique em Run workflow, ou:

```bash
gh workflow run issue-size-set.yml
gh workflow run issue-claude-agent.yml
gh workflow run issue-claude-agent.yml -f issue=<número>
```

O campo `issue` existe só na Issue Claude Agent e aceita apenas dígitos. Vazio, ela pega a P mais antiga que pode ser tratada. Com o número de uma issue que não pode ser tratada, a execução termina sem chamar o Claude e informa o motivo.
