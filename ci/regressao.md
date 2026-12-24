# Regressão do app

Num PR de `release/*` para a `main`, o `app-regression` instala o app, passa pelos cenários essenciais do Notion,
valida a evidência e pede a aprovação de uma pessoa. Nos outros PRs para a `main`, termina verde na hora.

```mermaid
flowchart LR
  S[Scenarios] --> G[Regression] --> A[Approval] --> R[Result]
```

| Job | O que faz |
| --- | --- |
| `Scenarios` | Roda os testes do motor, espera o `pipeline / Result` do commit (até 45 minutos) e lê os cenários do Notion na hora |
| `Regression` | No Windows: compila, monta e testa o instalador, instala o app, dirige os cenários, valida a evidência e dá o veredito |
| `Approval` | Para no environment `release-evidence` até uma pessoa aprovar. Só chega aqui se o `Regression` passou |
| `Result` | Verde se o PR não é de release ou se tudo passou. Job que falhou, foi cancelado ou pulado o deixa vermelho |

O check se chama `regression / Result`, à parte do `pipeline / Result`.

- **Uma regressão por branch:** um push novo cancela a anterior, mesmo esperando aprovação
- **O instalador testado é o que o app instala:** tudo acontece no mesmo job, e o sha256 é conferido
- **Base do Notion não compartilhada com a integração:** o `Scenarios` falha e diz isso

## Evidência

| O quê | Onde |
| --- | --- |
| Relatório num arquivo só | `evidencias-regressao-<versão>-<nº da execução>.html`, que o GitHub abre no navegador (pede login). O link fica no resumo da execução e num comentário único do PR, com uma linha por rodada, inclusive as que falharam. Dura 90 dias |
| Pacote completo | Artefato `evidencias-<versão>`: `index.html` e um `<id>.html` por cenário, `results.json`, GIFs, imagens, `installer.json` e `SHA256SUMS` |
| Execução bruta | Artefato `regression`: uma imagem por passo, sem marcas, e um GIF por cenário. É o que o `regression-accept` lê |

A validação compara o valor esperado com o lido, a imagem com a referência, e procura diálogos inesperados.

**O que foi compilado:** num PR, o checkout é o merge da branch com a `main`, não a branch. Por isso o
`installer.json` guarda, além do commit, a *tree* do que foi compilado (`git rev-parse HEAD^{tree}`). Nada compara
essa tree com a da `main`: no merge, o `app-distribution` compila o instalador de novo.

## O que fica no repositório do app

O workflow só ordena os jobs e guarda a aprovação. O motor, as frases, os dados de teste e as imagens ficam em
`tests/regression/` do `Maria-Cacau-App`, então o PR que muda um teste muda o motor junto. O
[README da pasta](https://github.com/Maria-Cacau/Maria-Cacau-App/blob/main/tests/regression/README.md) explica como
escrever um cenário e aceitar imagens (`regression-accept`).

| Em `tests/regression/engine/` | Para quê |
| --- | --- |
| `cli.py <comando>` | `selftest`, `scenarios`, `resolution`, `run`, `validate`, `verdict` e `result`. As entradas chegam por variável de ambiente (`TESTS_DIR`, `HEAD_SHA`, `VERSION`, `REFERENCES_DIR`...) |
| `requirements-linux.txt`, `requirements-windows.txt` | Pacotes fixados de cada sistema |

O repositório também precisa do environment `release-evidence` com os revisores.

## `regression.yml`

```yaml
name: regression

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, ready_for_review, converted_to_draft]

concurrency:
  group: pr-${{ github.workflow }}-${{ github.ref }}
  # Um push novo troca a execução, o draft para e o ready recomeça
  cancel-in-progress: true

permissions: {}

jobs:
  regression:
    if: ${{ !github.event.pull_request.draft }}
    permissions:
      contents: read
      checks: read
      pull-requests: write  # comentário com o link da evidência; sem ela o workflow não inicia
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/app-regression.yml@v3
    with:
      app-id: D68E7972-373F-4899-9F20-06DF1460B5F2
      include-package-data: tzdata mc_designsystem maria_cacau_backend
      # Essenciais que podem ficar sem teste: aparecem no relatório e não reprovam.
      allowed-missing: MCBDD-87 MCBDD-88 MCBDD-89 MCBDD-90 MCBDD-91 MCBDD-92 MCBDD-93 MCBDD-94 MCBDD-108
      references-dir: ''    # vazio = tests/regression/references
    secrets:
      notion-token: ${{ secrets.NOTION_EVIDENCE_TOKEN }}
```
