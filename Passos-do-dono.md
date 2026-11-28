# Passos do dono do repositório

O que fica fora do código e continua valendo para quem é dono do repositório.

## Uma vez

1. Ter conta no npm e ser dono do escopo `@felipe-sant`, com verificação em dois fatores.
2. Manter ligada, em Settings, Actions, General, a opção "Allow GitHub Actions to create and approve pull requests". Sem ela, a automação não consegue abrir o pull request de versão.
3. Ligar o trusted publishing (o modo em que o npm aceita a publicação vinda deste repositório, sem token guardado) na página do pacote no npm, com o dono `felipe-sant`, o repositório `claude-kit` e o workflow `release.yml`. O npm só deixa ligar isso em um pacote que já existe, e a ligação expira se a primeira publicação feita por ela não acontecer em 2 dias.

## Em todo pull request de versão

Logo antes do merge, feche e reabra o pull request e espere o CI passar (veja [Versão e publicação](Versao-e-publicacao)).

## Para o agente de issues

O [agente de issues](Agente-de-issues) usa segredos do repositório, só pelos nomes aqui (os valores nunca vão para a wiki ou para o código):

- `CLAUDE_CODE_OAUTH_TOKEN`: acesso do Claude às automações.
- `APP_ID` e `APP_PRIVATE_KEY`: o aplicativo do GitHub que abre o pull request do agente. Se não existirem, a automação tenta o segredo `PR_OPEN_TOKEN` e, por último, o token padrão do GitHub, caso em que o pull request abre sem disparar o CI.
