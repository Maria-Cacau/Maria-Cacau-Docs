# Wiki e ajuda do app

## Wiki publicada no merge

A mudança de wiki entra junto com o PR. A wiki é outro repositório git (`<repo>.wiki.git`):

1. O texto é preparado na branch `pr-<número>` da wiki
2. No merge do PR, o `wiki-sync` junta essa branch na wiki e a apaga

PR sem branch na wiki não faz nada. Em conflito, o workflow falha e a branch fica
([detalhes](https://github.com/Kings-Platform/KingsActions/wiki/Workflow-wiki-sync)).

```yaml
name: wiki-sync

on:
  pull_request:
    types: [closed]

permissions: {}

jobs:
  wiki-sync:
    # Só repassa o número do PR; nunca faz checkout do código do PR.
    if: github.event.pull_request.merged == true
    permissions:
      contents: write
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/wiki-sync.yml@v3
    with:
      pr-number: ${{ github.event.pull_request.number }}
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

## Ajuda do app no PR

A ajuda do app mora na wiki do `Maria-Cacau-App`. O job `Docs` do [pipeline do app](pipeline-pr.md#app) confere duas
coisas, sempre as duas: a label e o site.

### Regra das labels

Um PR `enhancement` precisa mudar a ajuda. As labels são lidas na hora em que o job roda.

| Label do PR | Resultado |
| --- | --- |
| `no-docs` | Passa, junto com qualquer outra label |
| `enhancement` | Passa se a wiki tem a branch `pr-<número>`; senão falha |
| Qualquer outra, ou nenhuma | Passa |

**Vermelho:** preparar o texto na branch `pr-<número>` da wiki, ou pôr `no-docs` quando a ajuda não muda. Wiki
inacessível também falha, nunca passa.

**PR de épica** (`epic/*` do próprio repositório): a ajuda chegou pelos PRs menores. Passa quando a wiki publicada tem o
commit `Merge wiki for #<n>` de ao menos um PR mergeado na épica. São olhados os 300 PRs fechados mais recentes dela.

Trocar `enhancement` ou `no-docs` depois da execução roda o job de novo ([reexecução](pipeline-pr.md#reexecução)). A
branch criada na wiki depois não dispara nada: *Re-run job* no `Docs`.

### Site de ajuda

O job baixa a wiki (a branch do PR, ou a publicada), instala `tools/docs_site/requirements.txt` e roda
`python -m tools.docs_site`. Se falhar, as últimas 10 linhas da saída viram a anotação do erro. Sem a pasta
`tools/docs_site` na branch, é pulado com um aviso.

O código do PR roda num passo sem token: a wiki é lida antes, com um token só de leitura.
