# Versão e publicação

Do pull request com nota até a versão no npm, em ordem.

## 1. O pull request de versão

Quando um pull request com nota de tipo entra na `main`, a automação Version abre, ou atualiza, o pull request "Chore :see_no_evil: Atualiza versão e CHANGELOG", na branch `changeset-release/main`. Ele traz:

- a nova versão no `package.json` e no `package-lock.json`;
- o CHANGELOG;
- o `.claude/` regenerado. Para isso, a automação apaga o registro de instalação e roda o sync de novo, de modo que cada arquivo registre a nova versão.

Só notas vazias não abrem pull request de versão.

## 2. O merge do pull request de versão

O merge cai na `main` e dispara a automação Release, que decide o que fazer a partir da versão do `package.json`:

| Situação | Resultado |
| --- | --- |
| A tag `vX.Y.Z` já existe | Não faz nada. |
| A versão é abaixo da 1.0.0 | Não publica nem cria Release. |
| A versão não está no npm | Publica no npm e cria a tag e o Release. |
| A versão já está no npm | Não publica de novo, mas cria a tag e o Release. |

O Release usa como texto a seção daquela versão no CHANGELOG, e a tag aponta para o commit do merge.

## 3. A publicação

A publicação usa o trusted publishing do npm, um modo em que o npm aceita publicar direto a partir deste repositório no GitHub, sem senha nem chave guardada: não há token do npm guardado no repositório, e as versões automáticas saem com prova de origem. O passo de ligar isso no npm está em [Passos do dono do repositório](Passos-do-dono).

A ordem dos passos é publicar primeiro e criar a tag e o Release depois. Por isso, se a publicação falha, a tag não é criada, e rodar a automação de novo tenta publicar outra vez.

## CI no pull request de versão

O pull request de versão é aberto com o token padrão do GitHub, e pull request aberto assim não dispara o CI. Antes de cada merge dele, depois da última atualização automática, feche e reabra o pull request e espere o CI passar.

O pull request do [agente de issues](Agente-de-issues) é diferente: ele é aberto com o aplicativo do GitHub e dispara o CI normalmente.
