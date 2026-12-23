# Bot, padronização e sync

## Kings Actions Bot

`main`, `develop` e `epic/**` têm rulesets que só o GitHub App **Kings Actions Bot** contorna, e um push feito com o
`GITHUB_TOKEN` não dispara outros workflows. Por isso a CI escreve no repositório pelo bot. O motivo
completo e o alcance do token estão na [wiki do
KingsActions](https://github.com/Kings-Platform/KingsActions/wiki/Kings-Actions-Bot).

O repositório passa a chave da org a cada workflow que escreve; o id do App vem da variável
`KINGS_ACTIONS_BOT_CLIENT_ID`:

```yaml
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

### Sem a chave

| Workflow | O que acontece |
| --- | --- |
| `gitflow-sync`, `wiki-sync` | Não iniciam: o secret é obrigatório |
| Pipelines de PR | O `Self-update` não faz nada; o commit de snapshots sai com o token padrão e fica sem checks |
| `app-distribution`, `app-dev-release`, `module-release`, `module-dev-release`, `assets-release`, `pr-release`, `code-standardize`, `ui-snapshot-accept` | Escrevem com o token padrão, que os rulesets podem recusar e que não dispara a CI |

As permissões do App e o bypass de cada ruleset estão em
[`novo-repositorio.md`](../workflow/novo-repositorio.md#bypass).

## Padronização do código

O `code-standardize` ordena os imports com o ruff, formata com `format: true`, atualiza o grafo do graphify e commita
como o bot. Se nada muda, não commita, então o push dele não entra em laço. PR de fork é pulado.

| Repositório | Gatilho | Onde o commit entra |
| --- | --- | --- |
| Módulo | Push em `epic/**` e PR para a `main` | Na épica, ou na branch do PR, antes do merge |
| App | Push em `develop` e `epic/**` | Na própria branch |

Não roda em push na `main`: o commit do bot a deixaria à frente das outras branches, depois da tag.

```yaml
name: code-standardize

on:
  push:
    branches: ['epic/**']
    paths: ['src/**/*.py', 'tests/**/*.py']
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, ready_for_review]
    paths: ['src/**/*.py', 'tests/**/*.py']
  workflow_dispatch:

permissions: {}

jobs:
  standardize:
    if: ${{ github.event.pull_request.draft != true }}
    permissions:
      contents: write
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/code-standardize.yml@v3
    with:
      format: true
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

## Sync `main` → `develop`

Num repositório com `develop`, cada push na `main` faz o bot abrir o PR de sync, da branch `sync/main-to-develop`, com
as labels `CI-CD`, `no-evidence` e `gitflow-sync`. As três precisam existir no repositório.

1. O PR roda o pipeline normal
2. Com o `Result` verde, o `Self-update` faz o merge commit, só se todo commit do PR já está na `main`
3. Com conflito, o bot comenta marcando `Maria-Cacau/admin` (input `notify`) e uma pessoa resolve. O PR ganha um commit
   novo, então o merge também fica com ela

Se a `develop` já tem tudo, nada acontece. O bot precisa de bypass nos rulesets da `develop`.

```yaml
name: gitflow-sync

on:
  push:
    branches: [main]

permissions: {}

jobs:
  gitflow-sync:
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/gitflow-sync.yml@v3
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```
