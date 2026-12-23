# Release do app

O caminho do PR de release está em [`git.md`](../workflow/git.md#pr-de-release). Aqui, os workflows.

```mermaid
flowchart LR
  P["pr-release (manual)"] --> PR["PR release/X.Y.Z"] --> G[regressão] --> M[merge na main]
  M --> D[app-distribution] --> S[site de ajuda]
  M --> Y["gitflow-sync (main → develop)"]
```

| Workflow | O que faz |
| --- | --- |
| `pr-release` | Cria a `release/X.Y.Z`, sobe a versão no `pyproject.toml` e no badge do README e abre o PR para a `main` |
| [`regression`](regressao.md) | Testa o app instalado e pede a aprovação de uma pessoa |
| `app-distribution` | Se a versão mudou: roda a CI, gera o instalador, testa e publica a release |
| `app-dev-release` | O mesmo, de qualquer branch, como pré-release `X.Y.Z-dev.N`. Execução manual |
| [`gitflow-sync`](bot.md#sync-main--develop) | Leva a `main` de volta para a `develop` |

A versão do app fica no `pyproject.toml`, não no título do PR.

## CI antes do build

Com `ci: true`, o build só começa depois da CI do app (compila, importa tudo, ruff, smoke e testes) no Windows. O app
liga nos dois.

| | `app-distribution` | `app-dev-release` |
| --- | --- | --- |
| CI | Só quando a versão mudou; não dá para pular | `skip-ci` pula |
| Teste do instalador | Não dá para pular | `skip-installer-test` pula |

Cada opção de pular é independente e abre as notas da pré-release com o aviso e quem pulou.

O `include-package-data` lista os pacotes cujos arquivos de dados vão no executável. **Se faltar um, o build passa e o
app quebra ao abrir.** O app usa `tzdata mc_designsystem maria_cacau_backend`, e o valor precisa ser igual em
`app-distribution.yml`, `app-dev-release.yml` e `regression.yml`.

## Instalador

Com `installer: true`, o app sai como instalador por usuário (Inno Setup), num zip com um `latest.json` assinado ao
lado. Sem ele, sai o `.exe` solto.

| Precisa de | O que é |
| --- | --- |
| `app-id` | GUID que identifica o app no instalador, o mesmo em toda release |
| Secret `release-signing-key` | Chave privada Ed25519 (PEM ou base64 dos 32 bytes) que assina o `latest.json` |

Antes de publicar, o instalador é [testado de
verdade](https://github.com/Kings-Platform/KingsActions/wiki/Action-installer-test): instala, abre o app, atualiza a
partir da última release com instalador (quando existe) e desinstala. Se falhar, **nada é publicado**, e os logs e
prints ficam como artefato da execução. A pasta de dados (`~/.mariacacau`), o log e o jeito de reconhecer uma janela
de erro em português já vêm do `Maria-Cacau-Actions`.

## `app-distribution.yml`

```yaml
name: app-distribution

on:
  push:
    branches: [main]
    paths: ['pyproject.toml']
  workflow_dispatch:
    inputs:
      clear-cache:
        description: "Limpar o cache do Nuitka antes de rodar (rebuild limpo)"
        required: false
        type: boolean
        default: false

permissions: {}

jobs:
  app-distribution:
    permissions:
      contents: write
      pull-requests: read
      actions: write
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/app-distribution.yml@v3
    with:
      clear-cache: ${{ inputs.clear-cache || false }}
      ci: true
      installer: true
      app-id: D68E7972-373F-4899-9F20-06DF1460B5F2
      include-package-data: tzdata mc_designsystem maria_cacau_backend
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
      release-signing-key: ${{ secrets.RELEASE_SIGNING_KEY }}

  deploy:
    needs: app-distribution
    if: needs.app-distribution.outputs.released == 'true'
    permissions:
      contents: read
      pull-requests: read
      pages: write
      id-token: write
    uses: ./.github/workflows/site-publish.yml
    with:
      ref: ${{ needs.app-distribution.outputs.tag }}
```

O `deploy` publica o site de ajuda a partir da tag. O `released` só é `'true'` quando esta execução publicou a release:
fica vazio se nada foi publicado e `'false'` se a release já existia.

## `app-dev-release.yml`

O job é o mesmo, sem o `deploy`, com estas diferenças:

```yaml
on:
  workflow_dispatch:
    inputs:
      bump:
        description: "Próxima versão a partir da última release (major para dev release de épica)"
        required: false
        type: choice
        options: [patch, minor, major]
        default: patch
      clear-cache:
        description: "Limpar o cache do Nuitka antes de rodar (rebuild limpo)"
        required: false
        type: boolean
        default: false
      skip-ci:
        description: "Pular o CI: gera a versão sem rodar os testes; a pré-release avisa"
        required: false
        type: boolean
        default: false

permissions:
  contents: write
  actions: write

jobs:
  app-dev-release:
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/app-dev-release.yml@v3
    with:
      bump: ${{ inputs.bump }}
      clear-cache: ${{ inputs.clear-cache }}
      ci: true
      skip-ci: ${{ inputs.skip-ci }}
      # installer, app-id, include-package-data e secrets: iguais aos do app-distribution
```

## `pr-release.yml`

```yaml
name: pr-release

on:
  workflow_dispatch:
    inputs:
      bump:
        description: Tipo de bump de versão
        required: true
        type: choice
        options: [major, minor, patch]

permissions:
  contents: write
  pull-requests: write

jobs:
  pr-release:
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/pr-release.yml@v3
    with:
      branch: develop
      bump: ${{ inputs.bump }}
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

Se a branch de release já existe, ela é reaproveitada, sem subir a versão de novo.
