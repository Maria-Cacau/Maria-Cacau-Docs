# Novo repositório

Checklist de todo repositório novo da Maria Cacau. As regras de git, evidência e release ficam em
[`git.md`](git.md) e [`evidence.md`](evidence.md); aqui só o que o repositório precisa ter configurado para elas
valerem. Referência viva: `Maria-Cacau/MC-Assets` (branch `ci/actions-v3` ou `main`).

## 1. Configurações do repositório

| Configuração | Valor | Por quê |
| --- | --- | --- |
| Merge | Só squash (merge commit desligado) | Um commit por entrega na `main` ([`git.md`](git.md#merge)) |
| Título do squash | `PR_TITLE` | A release lê o tipo no título do PR |
| Mensagem do squash | `PR_BODY` | Commits de bot com `[skip ci]` não chegam à `main` e não pulam o CI |
| Auto-merge | Ligado | Os PRs de sync e de release precisam dele |
| Apagar branch no merge | Ligado | Regra de branches de [`git.md`](git.md#branches) |

## 2. Rulesets

| Ruleset | Branches | Regras |
| --- | --- | --- |
| `main` | Branch padrão | `deletion`, `non_fast_forward`, `pull_request` (squash, 1 aprovação, review de code owner) |
| `protected-branches` | `main`, `develop` | `deletion`, `non_fast_forward` |
| `protected-epics` | `epic/**` | `deletion`, `non_fast_forward` |
| `required-checks` | `main`, `develop`, `epic/**` | Só o check `pipeline / Result` |
| `quality-rules` | `develop` | `pull_request`. Só nos repositórios de app, que têm `develop` |

### Bypass

| Quem | `main` | `quality-rules` e `required-checks` |
| --- | --- | --- |
| Papel Repository admin | Sempre | Sempre |
| `kings-actions-bot` (GitHub App) | Só via PR (`pull_request`) | Sempre; é quem faz os commits do `code-standardize` |
| `kings-agent` (bot da IA) | Nunca | Nunca |

O `kings-agent` nunca entra na lista: a IA não mergeia código sozinha.

## 3. Workflows

Os três chamam `Maria-Cacau/Maria-Cacau-Actions` na tag `v3`. `pr.yml` tem um único job, `pipeline`, e o check
`pipeline / Result` é o único exigido. Draft não roda pipeline ([`git.md`](git.md#prs-empilhados)). O exemplo vem
do `MC-Assets`; o `uses` do `pr.yml` muda por repositório (`assets-pipeline.yml` ali).

`.github/workflows/pr.yml`

```yaml
name: pr

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

permissions: {}

jobs:
  pipeline:
    # Nothing starts on a draft: marking the PR ready for review starts the run, and so does doing it again.
    if: ${{ github.event.pull_request.draft != true }}
    permissions:
      actions: write
      contents: read
      pull-requests: read
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/assets-pipeline.yml@v3
    with:
      pr-title: true
    secrets:
      notion-token: ${{ secrets.NOTION_EVIDENCE_TOKEN }}
      notion-sync-token: ${{ secrets.NOTION_EVIDENCE_SYNC_TOKEN }}
```

`.github/workflows/recheck.yml`

```yaml
name: recheck

# Re-runs the title or the evidence check of pr.yml when an edit of the PR changes its verdict.
# Never a required check.
on:
  pull_request:
    types: [edited]

permissions: {}

jobs:
  recheck:
    # A draft has no run of pr.yml to re-run.
    if: ${{ github.event.pull_request.draft != true }}
    permissions:
      actions: write
      pull-requests: read
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/recheck.yml@v3
    secrets:
      notion-token: ${{ secrets.NOTION_EVIDENCE_TOKEN }}
```

`.github/workflows/ci-self-update.yml`

```yaml
name: ci-self-update

# A PR that only touches .github/ is merged by the bot once
# `pipeline / Result` is green; the workflow_run trigger re-runs it when the pipeline finishes.
on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened, ready_for_review]
  workflow_run:
    workflows: [pr]
    types: [completed]

permissions: {}

jobs:
  ci-self-update:
    permissions:
      pull-requests: read
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/ci-self-update.yml@v3
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

## 4. Regra do ci-self-update

O PR é mergeado em squash pelo `kings-actions-bot`, sem review humano, quando **todas** valem:

- Foi aberto por `kings-agent[bot]`.
- Muda só arquivos em `.github/`.
- O título não tem `[MAJOR]`, `[MINOR]` nem `[PATCH]`.
- `pipeline / Result` está verde.

Qualquer outro PR segue o review normal. O workflow roda de novo no `workflow_run` do `pr` porque o check só fica
verde depois do pipeline.

**Por que não é auto-merge:** o auto-merge do GitHub ignora o bypass do ruleset e esperaria a aprovação humana
que a regra dispensa. O bot mergeia direto, usando o bypass `pull_request` da `main`.

## 5. Pré-requisitos da organização

| Item | Valor |
| --- | --- |
| GitHub App `kings-actions-bot` | Instalado no repositório, com `contents: write` e `pull_requests: write` |
| Secret da org `KINGS_ACTIONS_BOT_PRIVATE_KEY` | Visível para todos os repositórios |
| Variável da org `KINGS_ACTIONS_BOT_CLIENT_ID` | Visível para todos os repositórios |

## 6. Labels

| Label | Uso |
| --- | --- |
| `gitflow-sync` | PR de sync entre branches |
| `CI-CD` | PR do tipo `CI` |
| `no-evidence` | PR sem evidência própria ([`evidence.md`](evidence.md)) |
| `no-version` | Merge sem versão nova, quando o repositório tem CI de release |
| `enhancement`, `bug`, `documentation`, `tests`, `tests:automation`, `tests:smoke`, `tests:unit`, `design-system` | As de [`git.md`](git.md#labels), conforme o tipo do PR |

PR de sync (`main` → `develop`) entra com **merge commit**, nunca squash ([`git.md`](git.md#sync-entre-branches)).
Label que falta no repositório novo é criada por quem configura o repositório, não pela IA.
