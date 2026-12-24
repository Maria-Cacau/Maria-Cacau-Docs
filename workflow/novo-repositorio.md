# Novo repositório

Checklist de todo repositório novo da Maria Cacau. As regras de git, evidência e release ficam em
[`git.md`](git.md) e [`evidence.md`](evidence.md); aqui só o que o repositório precisa ter configurado para elas
valerem. Referência viva: `Maria-Cacau/MC-Assets` (branch `main`).

## 1. Configurações do repositório

| Configuração | Valor | Por quê |
| --- | --- | --- |
| Merge | Squash; merge commit ligado também em repositório com `develop` ou com `epic/*` | Um commit por entrega na `main` ([`git.md`](git.md#merge)); o sync e os PRs para `develop` ou `epic/*` usam merge commit |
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

**Só rulesets, nunca a branch protection antiga junto.** As duas valem ao mesmo tempo, e a antiga não conhece o
bypass do ruleset: com ela ligada, o `Self-update` é recusado por falta de review.

## 3. Workflows

Os dois chamam `Maria-Cacau/Maria-Cacau-Actions` na tag `v3`. `pr.yml` tem dois jobs: `pipeline`, em que o check
`pipeline / Result` é o único exigido, e `actions-flow-diff` (do KingsActions, na tag `v2`), que comenta no PR o
desenho dos workflows que ele muda e nunca segura o merge. Draft não roda pipeline
([`git.md`](git.md#prs-empilhados)). O exemplo vem do `MC-Assets`; o `uses` do `pr.yml` muda por repositório
(`assets-pipeline.yml` ali).

Os outros workflows, conforme o tipo do repositório (evidência, release, wiki, sync), estão em [`ci/`](../ci/README.md).

`.github/workflows/pr.yml`

```yaml
name: pr

on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review, converted_to_draft]

concurrency:
  group: pr-${{ github.workflow }}-${{ github.ref }}
  # A newer push replaces the run, turning the PR into a draft stops it, and marking it ready starts over.
  cancel-in-progress: true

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
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}

  # Beside the pipeline and never a required check: a drawing that fails must not hold a merge.
  actions-flow-diff:
    if: ${{ github.event.pull_request.draft != true }}
    permissions:
      contents: read
      pull-requests: write
    uses: Kings-Platform/KingsActions/.github/workflows/actions-flow-diff.yml@v2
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

## 4. Self-update: PR só de CI entra sozinho

`Self-update` é o último job do `pipeline`, depois do `Result`. Não é check exigido e não tem arquivo próprio no
repositório: basta passar o secret `actions-bot-private-key` no `pr.yml`. Sem o secret, ele não faz nada.

O PR é mergeado em squash pelo `kings-actions-bot`, sem review humano, quando **todas** valem:

- Foi aberto por `kings-agent[bot]`.
- Muda só arquivos em `.github/`.
- O título não tem `[MAJOR]`, `[MINOR]` nem `[PATCH]`.
- `pipeline / Result` está verde.

Qualquer outro PR segue o review normal. O bot só mergeia o commit que passou na CI: um push depois do check
cancela o merge.

**Mudança de CI em todos os repositórios** (um parâmetro novo, um workflow novo): a IA abre um PR desses em cada
repositório, no mesmo lote, com título `[NONE]`, e cada um entra sozinho quando fica verde. Não existe cópia central
dos workflows nem distribuição automática.

**Por que não é um workflow com `workflow_run`:** esse gatilho é inseguro (o `Verify` barra) e só funciona depois
que o arquivo já está na `main`.

**Por que não é auto-merge:** o auto-merge do GitHub ignora o bypass do ruleset e esperaria a aprovação humana
que a regra dispensa. O bot mergeia direto com `gh pr merge --admin`, a única forma de o `gh`
usar o bypass `pull_request` da `main`. O `--admin` é só desse job.

## 5. Pré-requisitos da organização

| Item | Valor |
| --- | --- |
| GitHub App `kings-actions-bot` | Instalado no repositório, com `contents: write` e `pull_requests: write` |
| Secret da org `KINGS_ACTIONS_BOT_PRIVATE_KEY` | Visível para todos os repositórios |
| Variável da org `KINGS_ACTIONS_BOT_CLIENT_ID` | Visível para todos os repositórios |
| Propriedade personalizada `github-codeql-config-file` | Tipo texto; cada repositório com CodeQL define o próprio valor ([seção 7](#7-segurança)) |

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

## 7. Segurança

| Proteção | Onde ligar | O que faz |
| --- | --- | --- |
| Secret scanning e push protection | Configurações do repositório | Acha chaves de formato conhecido e recusa o push que traz uma |
| Alertas do Dependabot | Configurações do repositório | Avisa quando uma dependência já usada tem falha conhecida |
| GitLeaks | Nada a fazer: é o passo `Secret scan` do `Verify` | Procura senha e chave, inclusive sem formato conhecido, em cada commit do PR. O que fazer quando falha está no [`checks-vermelhos.md`](../ci/checks-vermelhos.md#secret-scan) |
| CodeQL | Configuração automática (*default setup*) | Procura falhas no código. Ligado no `Maria-Cacau-App` e no `MC-Backend` |

### CodeQL sem a pasta de testes

Servidor falso e dado de exemplo de teste dão alarme falso, então o padrão é o CodeQL não ler `tests/`. O
`Maria-Cacau-App` é a exceção: lista só parte das pastas, porque o motor do teste regressivo roda na CI com tokens e
continua na análise. Cada repositório guarda a própria lista, na ordem abaixo:

1. Ter `.github/codeql-config.yml` na `main` (o `MC-Module-Template` já traz) e nas `develop` e `epic/**` que já existirem:

   ```yaml
   name: CodeQL

   paths-ignore:
     - "tests/**"
   ```

2. Nas propriedades personalizadas do repositório, dar a `github-codeql-config-file` o valor
   `./.github/codeql-config.yml`.
3. Ligar a configuração automática do CodeQL.

**O arquivo vem antes da propriedade:** com ela ligada, a análise de uma branch sem o arquivo falha.
