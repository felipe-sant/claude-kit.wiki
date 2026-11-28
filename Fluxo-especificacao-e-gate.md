# Fluxo, especificação e gate

## Fluxo de uma tarefa

1. O `product-owner` define as regras e o escopo.
2. Um dev pede a especificação ao `sdd`, e você a aprova. Em tarefa pequena você pode dispensá-la.
3. Os devs implementam com TDD em lógica e comportamento, delegando as tarefas mecânicas e paralelas ao `executor`, com um commit atômico por tarefa.
4. O `reviewer` revisa, conferindo especificação e testes. Ele não aprova com achado em aberto.
5. O `designer` entra em mudanças visuais e o `qa` valida, se estiverem no time.

Dúvidas de regra vão ao `product-owner`; dúvidas maiores vão a você. Tudo passa pela orchestrator.

## Especificação

Fica em `.specs/<nome-da-branch>.md`, na worktree da tarefa (uma worktree é uma cópia de trabalho extra do repositório, em outra pasta e com a própria branch), e vai commitada com a branch.

- Tem tipo (funcionalidade ou bug), tamanho (pequena, média ou grande) e status.
- O status segue um ciclo: `em-revisao`, `aprovada`, `em-andamento` e, no fim, `implementada` (funcionalidade) ou `resolvida` (bug). O `sdd` grava a especificação nova sempre como `em-revisao` e só muda o status quando a mensagem diz que o usuário aprovou ou que o reviewer aprovou sem achado em aberto.
- Só o `sdd` escreve no arquivo. Devs e executores relatam cada tarefa feita à orchestrator (tarefa, commit e evidência), e ela passa o andamento a um `sdd` de andamento.
- Regras e critérios de aceite têm IDs (`RN-01`, `CA-01`) no formato "QUANDO ... ENTÃO o sistema DEVE ...".
- Cada tarefa traz de quem é, do que depende, o gate e se é paralela (`[P]`) ou mecânica (modelo econômico).
- Nada é codificado antes da sua aprovação, a menos que você dispense a especificação.

## Gate de verificação

O gate roda as mesmas checagens que o CI do projeto, em dois níveis:

- **Gate da tarefa**, em todo commit: typecheck, a checagem dos tipos do código (quando existe), o teste da tarefa, o lint, a análise automática que aponta erros e maus hábitos no código, e a checagem de formatação dos arquivos alterados (quando há formatador).
- **Gate de fase**, ao fim de cada fase do plano e antes do `reviewer`: build, suíte completa, lint completo e formatação completa.

O `sdd` descobre os comandos no projeto (`package.json`, `Makefile` ou CI) e os escreve na especificação. Se o typecheck leva minutos, ele marca `Typecheck lento`, com o tempo medido, e o typecheck passa para o gate de fase: commits intermediários podem não compilar.

## Vários agentes na mesma worktree

Os agentes compartilham o stage do git, a área onde ficam os arquivos já separados para o próximo commit. Por isso cada um adiciona só os próprios arquivos, por caminho exato, e commita com os caminhos explícitos. A regra `git-standard` detalha isso, e como isolar uma falha sem `stash` nem `reset`.

Commits, coautoria e o uso do `.env` pelos agentes estão resumidos no [README](https://github.com/felipe-sant/claude-kit#commits-coautoria-e-env).
