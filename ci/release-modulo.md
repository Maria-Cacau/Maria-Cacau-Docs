# Release de módulo Python

Vale para as bibliotecas publicadas no PyPI. O módulo de assets tem o próprio workflow, em [`assets.md`](assets.md).

- **A versão é a tag da última release** mais o tipo do título do PR; nenhum arquivo guarda a versão
- **O tipo é lido do commit do merge**, que é o título do PR: por isso o merge na `main` é sempre
  [squash](../workflow/git.md#merge), sem editar o assunto. PR sem tipo e sem a label `no-version` falha a release
- `NONE` termina verde, sem publicar

```mermaid
flowchart LR
  C["ci (ruff, testes, build)"] --> R["release (tag, GitHub Release, pacote)"] --> P[deploy / package]
  R --> S["deploy / site (opcional)"]
```

O pacote é montado **a partir da tag**. A tag não tem prefixo (`1.0.0`).

## `release.yml`

Com os valores do `MC-DesignSystem`. A execução manual escolhe o tipo em `release-type`.

```yaml
name: release

on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      release-type:
        description: Tipo da release numa execução manual (no push, vem do título do PR)
        type: choice
        options: [patch, minor, major]
        default: patch

permissions: {}

jobs:
  release:
    permissions:
      contents: write
      pull-requests: read
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/module-release.yml@v3
    with:
      release-type: ${{ inputs.release-type }}
      qt: true

  publish:
    name: deploy / package
    needs: release
    if: needs.release.outputs.released == 'true'
    runs-on: ubuntu-latest
    environment:
      name: pypi
      url: https://pypi.org/project/mc-designsystem/${{ needs.release.outputs.version }}/
    concurrency:
      group: pypi-deploy
      cancel-in-progress: false  # merges seguidos publicam em ordem
    permissions:
      id-token: write
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: python-dist
          path: dist
      - uses: pypa/gh-action-pypi-publish@7245906fb61fa33a13554f9d5fb856fe61758086  # v1.14.3
        with:
          skip-existing: true     # um re-run não pode falhar numa versão que já está no PyPI
```

O job do PyPI fica no repositório do módulo porque a publicação confiável do PyPI [não funciona dentro de um workflow
chamado](https://github.com/Kings-Platform/KingsActions/wiki/Python-modules#pypi-the-caller-owns-deploy). A action do
PyPI é de terceiro: fica fixada por hash e sobe junto com a do KingsActions.

## Antes da primeira release

1. Criar o environment `pypi` no repositório, limitado à `main`
   ([por quê](https://github.com/Kings-Platform/KingsActions/wiki/Delivery-graph#environments))
2. Cadastrar o *pending trusted publisher* no PyPI (Account settings → Publishing → GitHub):

| Campo | Módulo (`MC-DesignSystem`) | Assets (`MC-Assets`) |
| --- | --- | --- |
| PyPI project name | `mc-designsystem` | `maria-cacau-assets` |
| Owner | `Maria-Cacau` | `Maria-Cacau` |
| Repository name | `MC-DesignSystem` | `MC-Assets` |
| Workflow name | `release.yml` | `release.yml` |
| Environment name | `pypi` | `pypi` |

## Dev release

Uma pré-release de qualquer branch, para testar antes do merge. Execução manual do `dev-release.yml`:

```yaml
name: dev-release

on:
  workflow_dispatch:
    inputs:
      bump:
        description: "Próxima versão a partir da última release (major para dev release de épica)"
        type: choice
        options: [patch, minor, major]
        default: patch
      skip-ci:
        description: "Pular o CI: gera a versão sem rodar os testes; a pré-release avisa"
        type: boolean
        default: false

permissions: {}

jobs:
  dev-release:
    permissions:
      contents: write
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/module-dev-release.yml@v3
    with:
      qt: true
      bump: ${{ inputs.bump }}
      skip-ci: ${{ inputs.skip-ci }}
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

- A versão é `X.Y.Z-dev.N`: a próxima versão, conforme o `bump`, e o número da execução. Branch de épica que vira
  major usa `bump: major`
- `skip-ci` é para um build que precisa chegar ao QA antes de os testes ficarem prontos: as notas abrem com o aviso e
  quem pulou
- **Não vai para o PyPI.** O app instala pelo wheel da pré-release ou pela tag:

```bash
pip install "mc-designsystem @ https://github.com/Maria-Cacau/MC-DesignSystem/releases/download/1.0.1-dev.17/mc_designsystem-1.0.1.dev17-py3-none-any.whl"
pip install "mc-designsystem @ git+https://github.com/Maria-Cacau/MC-DesignSystem@1.0.1-dev.17"
```

Uma dependência assim não entra na `main` nem em `release/*`: o `Verify` barra.

O formato da versão e a configuração do `pyproject.toml` para o hatch-vcs ignorar as tags de dev release estão em [Dev
releases](https://github.com/Kings-Platform/KingsActions/wiki/Dev-releases). Sem ela, todo build depois do primeiro
dev release falha com `choosing custom numbers for the .devX distance is not supported`. O `MC-Module-Template` já
traz.

## Site de documentação

No PR, `site: true` monta o site. Para publicar no GitHub Pages, o `release.yml` ganha um job depois da release:

```yaml
  site:
    name: deploy / site
    needs: release
    if: needs.release.outputs.released == 'true'
    runs-on: windows-2025
    environment:
      name: github-pages
      url: ${{ steps.site.outputs.page-url }}
    concurrency:
      group: pages-deploy
      cancel-in-progress: false
    permissions:
      contents: read
      pull-requests: read
      pages: write
      id-token: write
    steps:
      - id: site
        uses: Maria-Cacau/Maria-Cacau-Actions/actions/module-site-publish@v3
        with:
          tag: ${{ needs.release.outputs.tag }}
```

- Monta a partir da tag e espera o [`wiki-sync`](wiki.md#wiki-publicada-no-merge) daquele merge, para os textos não
  saírem antigos
- Nunca liga o Pages: antes do primeiro uso, o dono liga em Settings → Pages → Source: GitHub Actions. Desligado, o
  passo falha e diz isso
- É um job só: o build roda com as permissões do Pages, e um deploy que falha refaz o build
