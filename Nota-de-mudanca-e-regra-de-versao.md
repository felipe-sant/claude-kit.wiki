# Nota de mudança e regra de versão

Todo pull request traz uma nota de mudança (changeset), criada no mesmo pull request. Ela diz o tipo da mudança e é o que gera a versão e o CHANGELOG.

## Como criar

- Com tipo: `npm run changeset` (interativo) e escolha major, minor ou patch.
- Vazia: `npm run changeset -- --empty`. Use para documentação, textos (como o README), CI e testes.
- Sem terminal (como um agente), crie o arquivo à mão em `.changeset/`. O nome é livre e único; o nome da branch é uma boa sugestão. O texto fica em português simples, em uma ou duas linhas.

Exemplo de nota com tipo:

```
---
"@felipe-sant/claude-kit": patch
---

Corrige a mensagem do ai-sync quando a pasta não existe.
```

A nota vazia tem só os dois `---`, sem tipo e sem texto.

## O que o CI confere

A checagem `Changeset` roda em todo pull request para a `main` e reprova o que não tem nota. O pull request de versão, aberto pela automação a partir de `changeset-release/main`, fica de fora dessa checagem.

## Qual tipo escolher

A tabela da regra de versão está na seção Contribuir do [README](https://github.com/felipe-sant/claude-kit#contribuir). Na prática:

- Remover ou renomear agente, regra ou skill, mudar o fluxo do time ou quebrar uma opção do `ai-sync` é major.
- Item novo, ou opção nova do comando, é minor.
- Texto, correção ou ajuste que não quebra nada é patch.
- Só documentação, CI ou testes: nota vazia.
- Só notas vazias não geram pull request de versão (veja [Versão e publicação](Versao-e-publicacao)).
- Mudança major nunca é tarefa pequena para o [agente de issues](Agente-de-issues).
