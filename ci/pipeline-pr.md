# Pipeline de PR

Um PR dispara **um** workflow, o `pr.yml`, que chama o pipeline do tipo do repositório. O único check exigido é
`pipeline / Result`. O `pr.yml` e o `recheck.yml` prontos para copiar estão em
[`novo-repositorio.md`](../workflow/novo-repositorio.md#3-workflows); o padrão geral, nos
[quatro fluxos do KingsActions](https://github.com/Kings-Platform/KingsActions/blob/main/.github/workflows/README.md).

| Repositório | Pipeline | Permissões do job `pipeline` | Secrets a mais |
| --- | --- | --- | --- |
| Docs | `docs-pipeline` | `actions: write`, `contents: read`, `pull-requests: read` | `claude-code-oauth-token` |
| Assets | `assets-pipeline` | As mesmas | — |
| Módulo Python | `module-pipeline` | `actions: write`, `contents: write`, `issues: write`, `pull-requests: write` | — |
| App | `app-pipeline` | As de docs | — |

As permissões são a união do que os jobs pedem; cada job de dentro recebe só o seu. No módulo, as de escrita são do
`Snapshot`, que commita e comenta. Os secrets comuns:

| Secret | Sem ele |
| --- | --- |
| `notion-token` | O pipeline não inicia: é obrigatório |
| `notion-sync-token` | O PR não é preenchido na evidência |
| `actions-bot-private-key` | O `Self-update` não faz nada, e o commit de snapshots não dispara a CI ([bot](bot.md#sem-a-chave)) |

## Regras de todos

- **Draft não roda nada:** é o `if` do `pr.yml` que segura. Passar para pronto inicia a execução, e voltar
  para draft cancela a que está rodando
- **Uma execução lista todos os problemas:** no `Verify` e no `Lint`, um passo que falha não impede os outros
- **Uma execução por PR:** a mais nova cancela a anterior, venha de um commit, do draft ou do ready. É o `concurrency`
  do `pr.yml`
- **`Result`:** verde só se todos passaram. Job pulado conta como verde só quando não se aplica ao PR; com o `Verify`
  ou o `Lint` vermelho, ou um job cancelado, ele fica vermelho
- **`Self-update`:** roda depois do `Result` e nunca é exigido
  ([regras](../workflow/novo-repositorio.md#4-self-update-pr-só-de-ci-entra-sozinho))

### `Verify`

É o mesmo em todos: só as regras do PR, sem instalar o projeto.

| Passo | O que confere |
| --- | --- |
| `PR title` | Tipo de release no título, com `pr-title: true` ([formato](../workflow/git.md#título-do-pr)). Só em PR para a `main`, a única branch que gera versão |
| `Workflow audit` | Segurança dos workflows (zizmor), falha em severidade `high` |
| `Secret scan` | Senha e chave em cada commit do PR. Nenhum input desliga |
| `Dependency review` | Dependência que o PR adiciona ou altera com falha conhecida |
| `Dev dependency check` | Dependência de pré-release no `pyproject.toml`, em PR para `main` ou `release/*`. Não existe no de docs |

### `Evidence`

Passa com a label `no-evidence`; senão exige uma EVD `Aprovada` na seção `Evidências` e escreve o PR nela. As regras
estão em [`evidence.md`](../workflow/evidence.md).

## Docs

```mermaid
flowchart LR
  V[Verify] --> D[Docs] --> R[Result]
  V --> E[Eval] --> R
  V --> EV[Evidence] --> R
```

| Job | O que faz |
| --- | --- |
| `Docs` | `links`: links relativos e âncoras de título, sem rede; link `http(s)` não é consultado. `markdownlint`: estrutura do Markdown. A config do repositório, se existir, vale sozinha; senão, a [padrão do KingsActions](https://github.com/Kings-Platform/KingsActions/wiki/Docs-repositories#markdownlint-config) |
| `Eval` | Uma IA responde os casos de `evals/*.yaml` lendo só o repositório, e um modelo juiz confere. Só reporta; pulado em PR de fork |

O `Eval` roda só os casos cujas fontes ou arquivo mudaram no PR. Usa o `CLAUDE_CODE_OAUTH_TOKEN` da org, que consome o
limite do plano; com a variável `CLAUDE_BILLING` em `api`, usa a chave da API. O resultado e o custo de cada caso saem
no resumo do job. O formato do caso e as regras de aprovação estão na [página do
`docs-eval`](https://github.com/Kings-Platform/KingsActions/wiki/Workflow-docs-eval).

PR de docs leva sempre a label `no-evidence`.

## Assets

```mermaid
flowchart LR
  V[Verify] --> A[Assets] --> R[Result]
  V --> P[Python] --> R
  V --> EV[Evidence] --> R
```

| Job | O que faz |
| --- | --- |
| `Assets` | Confere os arquivos de `resources`: SVG bem formado e seguro, nome em kebab-case, tamanho ([regras](https://github.com/Kings-Platform/KingsActions/wiki/Action-assets-check)) |
| `Python` | Gera o código ([gerador](assets.md#gerador)), testa e monta o pacote, sem publicar |

## Módulo Python

```mermaid
flowchart LR
  V[Verify] --> L[Lint] --> T[Tests] --> R[Result]
  V --> S[Snapshot] --> R
  V --> D["Site (opcional)"] --> R
  V --> E[Evidence] --> R
```

| Job | O que faz |
| --- | --- |
| `Lint` | `ruff check .`, `ruff format --check .` e, com `pylintrc.toml` na raiz, o pylint em `pylint-target`. Sem o arquivo, o pylint é pulado com um aviso. Com o input `openapi`, confere a spec; com `openapi-compatibility`, também se ela quebra a última release |
| `Tests` | Em cada combinação de `os` e `python-versions`: compila e roda os testes. O pacote é montado só na primeira, sem publicar |
| `Snapshot` | Compara as imagens dos componentes no Windows ([`snapshots.md`](snapshots.md)). Sem o arquivo de testes de snapshot, termina verde sem rodar |
| `Site` | Só com `site: true`: monta o site de documentação (`python -m docs_site`) com os textos da wiki, da branch `pr-<n>` dela quando existe, e guarda como artefato. Roda no Windows, para as imagens saírem com a mesma fonte dos snapshots |

O `Lint` só lê o código: instala a ferramenta, não o projeto. Vermelho, ele segura o `Tests`, que é mais caro.

## App

```mermaid
flowchart LR
  V[Verify] --> L[Lint] --> T[Tests] --> R[Result]
  V --> D["Docs (PR para develop)"] --> R
  V --> E[Evidence] --> R
```

| Job | O que faz |
| --- | --- |
| `Lint` | `ruff check` no pacote (sem `ruff format`) e o pylint, com `pylintrc.toml` na raiz |
| `Tests` | No `windows-2025`, do mais barato ao mais caro, parando na primeira falha: instala, compila, importa todos os módulos, smoke tests, testes unitários e a [trava de cobertura](#trava-de-cobertura) |
| `Docs` | Regra da ajuda do PR e montagem do site de ajuda ([`wiki.md`](wiki.md#ajuda-do-app-no-pr)). Só em PR para a `develop` |

O PR do app para a `main` também dispara a [regressão](regressao.md).

### Trava de cobertura

Dois limites, os dois bloqueiam: **80% das linhas que o PR adiciona ou altera** e **80% no total**. Os testes rodam uma
vez só; a trava lê o resultado.

- **Os limites ficam no `app-pipeline`**, não em input: um PR não baixa o próprio limite, nem pelo `pr.yml` nem pelo
  `pyproject.toml`
- **O que medir** fica no `pyproject.toml` do app (`[tool.coverage.run]`: `source`, `omit` e `relative_files = true`). O
  resumo do job lista o que está omitido, para um `omit` maior aparecer no review
- **Sem a configuração de cobertura**, a trava é pulada com um aviso. Apagá-la num PR não desliga a trava: o job falha
- **Linhas novas** são a diferença contra o ponto em que a branch saiu da base: branch atrasada não responde pelas
  linhas dos outros, e PR sem código medido passa
- **Saída:** o resumo do job traz os dois números e as linhas sem teste, que também são anotadas no PR

Como a medição funciona: [`coverage-gate`](https://kings-platform.github.io/KingsActions/actions/coverage-gate.html).

### PRs de release e de sync

| PR | `Verify` | `Evidence` | `Docs` |
| --- | --- | --- | --- |
| `release/X.Y.Z` → `main` | Barra dependência de pré-release. O título não é conferido: o app usa `pr-title: false` | Precisa da label `no-evidence` ou da EVD | Pulado |
| Sync → `develop` ou `epic/**` | Não confere dependência de pré-release | A label `no-evidence` passa | Só para a `develop`; a label `gitflow-sync` passa |

## Reexecução

O `pr.yml` escuta só abrir, commit novo, reabrir e pronto para review. O resto é lido na hora pelo job que depende dele:

| Mudança | Quem lê | Como reavaliar |
| --- | --- | --- |
| Título | `Verify` | O `recheck` reexecuta o `Verify` quando o veredito muda, e com ele os jobs seguintes |
| Descrição | `Evidence` | O `recheck` reexecuta o `Evidence` e o `Result` quando o veredito muda |
| EVD aprovada no Notion | `Evidence` | O `pre-merge` reexecuta o `Evidence` e o `Result` |
| Label `no-evidence` | `Evidence` | Nada dispara: *Re-run job* no `Evidence`, ou editar a descrição |
| Label `enhancement` ou `no-docs` (app) | `Docs` | O `recheck` reexecuta o `Docs` e o `Result` a cada troca, sem calcular veredito |

- O `recheck` roda o arquivo da branch do PR: branch sem ele não reavalia
- PR de fork não é reexecutado: o token dele não pode
- `recheck` e `pre-merge` nunca são checks exigidos

No app, o `recheck.yml` também escuta labels: `types: [edited, labeled, unlabeled]`.

### `pre-merge.yml`

Um webhook do Notion dispara este arquivo pelo nome, por isso o nome não muda. Ele confere os PRs abertos e reexecuta
só o `Evidence` dos que mudaram de veredito.

```yaml
name: pre-merge

on:
  workflow_dispatch:

permissions: {}

jobs:
  evidence:
    permissions:
      actions: write
      pull-requests: read
      contents: read
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/evidence-sweep.yml@v3
    secrets:
      notion-token: ${{ secrets.NOTION_EVIDENCE_TOKEN }}
```

O disparo roda o arquivo da branch padrão.

## Nomes dos checks

Com o job do `pr.yml` chamado `pipeline`: `pipeline / Verify`, `pipeline / Lint`, `pipeline / Tests` (um por
combinação da matriz), `pipeline / Docs / links`, `pipeline / Docs / markdownlint`, `pipeline / Eval / eval`,
`pipeline / Snapshot / commands`, `pipeline / Snapshot / snapshot / snapshot`, `pipeline / Evidence / evidence /
evidence` e `pipeline / Result`. Exigir só o `Result` deixa os outros mudarem livremente.

O `recheck` e o `pre-merge` procuram pelo nome os jobs `Verify`, `Evidence` e `Docs` e o passo `PR title`: renomear
quebra a reexecução.

## Por que alguns jobs não chamam o workflow pronto

`Tests`, `Assets` e `Python` repetem os passos em vez de chamar `python-module-ci`, `pyqt-app-ci` ou `assets-ci`. O
grupo de `concurrency` desses workflows cancelaria a execução a cada evento do PR, não só a cada commit; e o ruff
deles rodaria uma segunda vez. O `Docs` do pipeline de docs é um job à parte porque o KingsActions só oferece essa
checagem como workflow: copiar os passos duplicaria as versões fixadas.
