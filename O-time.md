# O time e como ele é montado

A lista de papéis está no [README](https://github.com/felipe-sant/claude-kit#o-time). Aqui estão o modelo de cada agente, o que ele faz de fato e como o time é montado.

## A orchestrator

Não é um agente: é a sessão principal depois de `/team-setup`. Ela é a única que fala com você, monta o time de cada tarefa e só delega.

## Agentes, modelos e papéis

| Agente | Modelo | Papel |
| --- | --- | --- |
| `product-owner` | sonnet | Fonte das regras de negócio. Consulta e cria tarefas, nunca define prioridade e só edita ou apaga tarefa a pedido explícito. |
| `sdd` | opus | Escreve a especificação da tarefa e é o único que escreve nela, inclusive o `Status`. Só um dev o chama. |
| `executor` | haiku | Ajudante dos devs. Executa uma tarefa da especificação, com teste primeiro, gate e commit. |
| `dev-frontend` | sonnet | Implementa telas. |
| `dev-backend` | sonnet | Implementa API, regras e dados. |
| `dev-mobile` | sonnet | Implementa aplicativos de celular. |
| `dev-devops` | sonnet | Infraestrutura, pipelines de entrega, containers e ambientes. |
| `dev-database` | sonnet | Modelagem, migrações e consultas. |
| `dev-fullstack` | sonnet | Tarefa pequena que atravessa tela e API, com uma pessoa só. |
| `dev-doc` | sonnet | Atualiza a documentação. Nunca define regra de negócio. |
| `reviewer` | opus | Revisa a entrega dos devs. Obrigatório sempre que houver dev na tarefa. |
| `qa` | sonnet | Valida a entrega e procura falhas de uso. |
| `designer` | sonnet | Visual e experiência de uso. |

## Como o time é montado

- O time é montado por tarefa, com quantos agentes do mesmo papel o escopo pedir, e o trabalho é dividido para rodar em paralelo.
- A orchestrator pede as regras ao `product-owner`, propõe a composição e confirma com você antes de delegar. O `reviewer` entra sempre que houver dev. `qa` e `designer` são opcionais: ela avisa que existem e você decide.
- Cada tarefa roda em uma worktree própria (uma worktree é uma cópia de trabalho extra do repositório, em outra pasta e com a própria branch), confirmada com você, para várias sessões trabalharem juntas no mesmo repositório.
- No início, ela pergunta um tema opcional para os nomes (por exemplo, personagens de um anime), o nome dela e o do `product-owner`. O nome de cada dev, do `reviewer`, do `qa` e do `designer` é perguntado só quando eles entram, uma pergunta por agente. Os nomes valem só para a sessão e seguem da abreviação do papel, como `Rika (PO)`.
- Ela mostra uma tabela com o que cada agente está fazendo quando o time é montado, quando uma fase muda, quando alguém trava e antes de te fazer uma pergunta.

## Memória do time

Os agentes compartilham uma memória por repositório, em `.claude/team-memory/`. Ela guarda só o que continua valendo depois da tarefa, é gravada somente a pedido seu e o `ai-sync` a mantém fora do git.

## Se um agente não aparece

Se a orchestrator não encontra o `product-owner` entre os agentes da sessão, ela avisa e para: o repositório não foi sincronizado ou a sessão foi aberta antes da sincronização. Rode o `ai-sync` e abra uma sessão nova.
