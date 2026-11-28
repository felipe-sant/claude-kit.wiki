# Subagentes ou time de agentes

O fluxo é o mesmo nos dois modos, e a escolha é sua.

| | Subagentes (padrão) | Time de agentes (opcional) |
| --- | --- | --- |
| Como ligar | Nada a fazer. | `npx ai-sync --teams` no repositório (no clone do claude-kit, `node bin/ai-sync.js --teams`). Grava `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` no `.claude/settings.local.json`, só seu e fora do git. `--no-teams` desliga. |
| Comunicação | Cada agente devolve o resultado a quem o chamou. | Os integrantes trocam mensagens entre si e com você pelo painel; os devs podem perguntar ao `product-owner` direto. |
| Consumo | Menor. | Bem maior: a documentação do Claude Code estima cerca de 7 vezes. |
| Indicado para | Tarefas em sequência ou que mexem nos mesmos arquivos. | Tarefas grandes, com partes independentes. |

## O que vale saber

- O recurso é experimental e vem desligado. O `ai-sync` nunca o liga sozinho, e ligar ou desligar exige abrir uma sessão nova.
- Com ele ligado, qualquer agente chamado com nome vira integrante e aparece no painel, mesmo sem você pedir um time.
- Só a orchestrator cria integrantes. Não há retomada: depois de `/resume`, ela recria quem sumiu e avisa você. Cada sessão tem um time só.
- A especificação continua a única fonte de verdade: a lista de tarefas do time só a espelha.
- Ao propor o time, a orchestrator avisa uma vez sobre o consumo maior e prefere subagentes em tarefa sequencial ou que mexa nos mesmos arquivos.
