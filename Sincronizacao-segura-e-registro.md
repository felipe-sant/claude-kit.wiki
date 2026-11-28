# Sincronização segura e registro

O `ai-sync` nunca apaga nem sobrescreve arquivo seu. Para saber o que é dele e o que é seu, ele mantém um registro em `.claude/claude-kit.lock.json`.

## O que o registro guarda

- Para cada arquivo instalado: o caminho, a versão do claude-kit e a impressão digital (hash) do conteúdo instalado.
- As configurações do Claude que o kit acrescentou ao `.claude/settings.json` (veja [Configuração base do Claude](Configuracao-base-do-Claude)).

Versione esse arquivo junto com o repositório.

## Como ele decide o que fazer com cada arquivo

| Situação do arquivo no seu repositório | O que o `ai-sync` faz |
| --- | --- |
| Não existe | Cria e registra. |
| Existe, igual ao do kit | Passa a acompanhá-lo, sem mudar nada. |
| Foi instalado antes e continua igual ao registro | Atualiza quando há versão nova e remove quando o item saiu do kit. |
| Foi instalado antes e você o editou | Não toca. Avisa e diz se há versão nova. |
| Existe, é diferente e o registro não o conhece | Não toca. Avisa que o arquivo é seu e que o kit tem uma versão. |

Rodar de novo com tudo em dia não muda nada.

## Forçar

Com `--force`, os arquivos em conflito que o kit entrega são sobrescritos e listados em "Sobrescritos". As edições sobrescritas não voltam: faça commit antes. Arquivos que não são do kit nunca são tocados, nem com `--force`.

## Quando o registro é apagado e recriado

- Sem registro, o `ai-sync` recria o arquivo e passa a tratar como do kit os arquivos idênticos aos que ele entrega. Os diferentes ficam como estão, com aviso.
- As configurações do `.claude/settings.json` com exatamente o mesmo valor do modelo do kit passam a constar como aplicadas pelo kit. Valor diferente só é sugerido. Configuração que o kit não entrega nunca entra no registro, e o arquivo de configurações não é alterado por isso.
- Risco conhecido: uma configuração igual ao modelo pode ter sido definida por você, e não pelo kit. Depois de recriar o registro, ela passa a contar como do kit.
- Se existe um registro anterior legível, ele manda: uma configuração que ele não lista continua sendo sua, mesmo igual ao modelo.
- O registro antigo `.claude/claude-core.lock.json` (de antes do nome claude-kit) é lido e migrado. Se estiver ilegível, o `ai-sync` para sem copiar nada e pede para corrigi-lo ou removê-lo.

No próprio repositório do claude-kit, a geração de versão apaga o registro de propósito antes de sincronizar, para que a versão gravada em cada arquivo acompanhe a nova versão.

## Sessões abertas

Quando agentes são instalados, atualizados ou removidos, o `ai-sync` avisa para abrir uma sessão nova do Claude: sessões abertas continuam com os agentes antigos. Se um dev não consegue chamar o `executor` ou o `sdd`, esse costuma ser o motivo.
