# CI

Como a CI dos repositórios da Maria Cacau funciona. O código fica no
[`Maria-Cacau-Actions`](https://github.com/Maria-Cacau/Maria-Cacau-Actions); aqui, o que cada parte faz e o que
fazer quando ela falha.

| Assunto | Dono |
| --- | --- |
| Pipeline de PR por tipo de repositório: jobs, eventos, reexecução | [`pipeline-pr.md`](pipeline-pr.md) |
| O que deixa cada check vermelho e como resolver | [`checks-vermelhos.md`](checks-vermelhos.md) |
| Versões das dependências travadas pelo `uv.lock` | [`versoes-travadas.md`](versoes-travadas.md) |
| Snapshots: como rodam e como aceitar | [`snapshots.md`](snapshots.md) |
| Wiki publicada no merge e a ajuda do app no PR | [`wiki.md`](wiki.md) |
| Release e dev release de módulo Python, PyPI e site | [`release-modulo.md`](release-modulo.md) |
| Módulo de assets: gerador e release | [`assets.md`](assets.md) |
| Release e dev release do app, instalador e site de ajuda | [`release-app.md`](release-app.md) |
| Regressão do PR de release do app | [`regressao.md`](regressao.md) |
| Bot que escreve no repositório, padronização do código e sync | [`bot.md`](bot.md) |
| Versão, validação e testes do próprio `Maria-Cacau-Actions` | [`manutencao.md`](manutencao.md) |

O que um repositório novo precisa ter configurado está em
[`novo-repositorio.md`](../workflow/novo-repositorio.md).

## Onde está o quê

| O que procurar | Onde |
| --- | --- |
| Inputs, secrets, padrões e permissões de cada workflow | [Catálogo do Maria-Cacau-Actions](https://maria-cacau.github.io/Maria-Cacau-Actions/) |
| A lógica genérica que ele chama | [Catálogo](https://kings-platform.github.io/KingsActions/) e [wiki](https://github.com/Kings-Platform/KingsActions/wiki) do KingsActions |

O `Maria-Cacau-Actions` só tem o que é específico da Maria Cacau: plugin `pyqt6`, pasta de assets do Nuitka, `tzdata`,
tag sem prefixo `v`, badge laranja, bases do Notion. Cada workflow dele chama o KingsActions com esses valores.

## Quem decide o quê

O repositório que usa um workflow declara o gatilho (`on:`), as permissões e os secrets, e chama a tag de major:

```yaml
jobs:
  standardize:
    permissions:
      contents: write
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/code-standardize.yml@v3
```

O `Maria-Cacau-Actions` não sabe *quando* roda, só *o que* faz. Um workflow chamado só tem as permissões que o job que o
chama concede.

## Workflows de cada repositório

| Arquivo | Dispara em | Módulo | Assets | Docs | App |
| --- | --- | --- | --- | --- | --- |
| `pr.yml` | PR pronto para review | `module-pipeline` | `assets-pipeline` | `docs-pipeline` | `app-pipeline` |
| `recheck.yml` | Edição do PR (no app, label também) | sim | sim | sim | sim |
| `pre-merge.yml` | Evidência que muda no Notion | só no `MC-DesignSystem` | sim | sim | sim |
| `release.yml` | Push na `main` | `module-release` | `assets-release` | — | — |
| `dev-release.yml` | Manual | `module-dev-release` | — | — | — |
| `code-standardize.yml` | Push em `epic/**` (no app, também `develop`); no módulo, PR para a `main` | sim | — | — | sim |
| `wiki-sync.yml` | PR mergeado | com wiki | — | — | sim |
| `ui-snapshot-accept.yml` | Checkbox do comentário | com snapshot | — | — | — |
| `pr-release.yml` | Manual | — | — | — | sim |
| `regression.yml` | PR para a `main` | — | — | — | sim |
| `app-distribution.yml` | Push na `main` que muda o `pyproject.toml` | — | — | — | sim |
| `app-dev-release.yml` | Manual | — | — | — | sim |
| `gitflow-sync.yml` | Push na `main` | — | — | — | sim |

Todo repositório também tem o `zizmor.yml` na raiz ([por quê](checks-vermelhos.md#workflow-audit)).
