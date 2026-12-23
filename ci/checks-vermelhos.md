# Checks vermelhos

O que deixa cada check vermelho e como resolver. O `Result` só repete o problema de outro job: comece pelo primeiro
vermelho. O que cada job faz está em [`pipeline-pr.md`](pipeline-pr.md).

| Check | Vermelho quando | O que fazer |
| --- | --- | --- |
| `Verify`, passo `PR title` | O título não tem o tipo de release e o PR não tem a label `no-version` | Corrigir o título ([formato](../workflow/git.md#título-do-pr)); o `recheck` roda o `Verify` de novo |
| `Verify`, passo `Workflow audit` | Um workflow tem falha `high` | [Workflow audit](#workflow-audit) |
| `Verify`, passo `Secret scan` | Um commit do PR tem senha ou chave | [Secret scan](#secret-scan) |
| `Verify`, passo `Dependency review` | O PR traz dependência com falha `high` ou `critical` | [Dependency review](#dependency-review) |
| `Verify`, passo `Dev dependency check` | PR para `main` ou `release/*` fixa pré-release (`-dev`, `.devN`) | Trocar pela versão oficial antes do merge |
| `Lint` | Ruff, pylint ou spec OpenAPI | Rodar o mesmo comando local ([comandos](#lint)) |
| `Tests` | Instalação, compilação, import ou teste falhou | O log do passo |
| `Tests`, passo `python-lock` | O `uv.lock` não bate com o `pyproject.toml` | [Versões travadas](versoes-travadas.md#falhas) |
| `Tests`, passo `Coverage gate` (app) | Menos de 80% nas linhas novas ou no total | Testar as linhas anotadas no PR ([regras](pipeline-pr.md#trava-de-cobertura)) |
| `Snapshot` | Imagem alterada ou com erro; em PR de fork, imagem nova também | [Aceitar ou corrigir](snapshots.md#aceitar) |
| `Site` | A montagem do site falhou | O log do passo |
| `Docs` (repositório de docs) | Link relativo ou âncora quebrada, ou markdownlint | A anotação mostra arquivo e linha |
| `Docs` (app) | PR `enhancement` sem mudança na ajuda, wiki inacessível ou site que não monta | [Ajuda do app](wiki.md#ajuda-do-app-no-pr) |
| `Assets` | SVG, nome ou tamanho fora da regra | A anotação mostra o arquivo |
| `Python` (assets) | Gerador, teste ou build falhou | [Erros do gerador](assets.md#erros-do-gerador) |
| `Evidence` | Sem EVD na seção `Evidências`, ou EVD não aprovada | Pôr o link e aprovar no Notion, ou usar `no-evidence` quando couber ([regra](../workflow/evidence.md)) |
| `regression / Result` (app) | Um job da regressão falhou, foi cancelado ou não foi aprovado | [`regressao.md`](regressao.md) |

## Secret scan

Procura senha e chave em cada commit do PR
([gitleaks](https://github.com/Kings-Platform/KingsActions/wiki/Action-gitleaks)). A anotação mostra arquivo, linha,
commit e regra, sem o valor.

| O achado é | O que fazer |
| --- | --- |
| Um segredo real | Revogar e gerar outro. Apagar o commit não basta: o valor já ficou público para quem lê o repositório |
| Um valor falso (teste, exemplo) | Comentário `gitleaks:allow` na linha. Se um commit anterior do PR já tem a linha, pôr no `.gitleaksignore` o fingerprint da anotação |

## Dependency review

Lê só o que o PR adiciona ou altera ([action](https://github.com/actions/dependency-review-action)). Falha em qualquer
escopo, inclusive ferramenta usada só na CI, porque ela também roda com o token do repositório.

- **Correção:** subir para a versão corrigida que aparece no resumo do job
- **Erro da API no log, e não uma falha de segurança:** rodar o job de novo
- **Alarme falso ou risco aceito:** não tem input; falar com o dono

| Pega | Não vê |
| --- | --- |
| Versão exata (`==`) | Dependência sem versão |
| Faixa em que todas as versões têm a falha | Faixa aberta (`>=x`) |
| `package-lock.json` e `uv.lock` | — |
| Action por tag exata (`@v40.0.0`), ou por major em que todas as versões têm a falha | Action fixada por SHA, ou major em que só parte das versões tem a falha |

Exige repositório público ou GitHub Advanced Security.

## Workflow audit

Audita os workflows com o [zizmor](https://docs.zizmor.sh). A política padrão só aceita tag móvel (`@v3`) de
`actions/*` e `Kings-Platform/*`; sem este `zizmor.yml` na raiz, toda chamada a `Maria-Cacau/*` é um achado `high`:

```yaml
rules:
  unpinned-uses:
    config:
      policies:
        actions/*: ref-pin
        Kings-Platform/*: ref-pin
        Maria-Cacau/*: ref-pin
        "*": hash-pin
  # actionlint rejects the `$/` syntax, so in-repo workflows keep the `./` form.
  self-repository:
    disable: true
```

Action de terceiro fica sempre fixada por hash. Rodar local: `zizmor --offline --min-severity high .`

## Lint

Use as versões dos inputs `ruff-version` e `pylint-version` do pipeline, que estão no
[catálogo](https://maria-cacau.github.io/Maria-Cacau-Actions/).

```bash
# módulo
ruff check .
ruff format --check .
pylint --rcfile pylintrc.toml --recursive=y src

# app
ruff check maria_cacau
pylint --rcfile pylintrc.toml maria_cacau
```

Com `openapi-compatibility` ligado, uma quebra na spec é aceita quando o título do PR tem `[MAJOR]`.

## O check que não chega

| Situação | Causa | Saída |
| --- | --- | --- |
| Commit de snapshots sem nenhum check | O commit saiu sem a chave do bot, e push com o token padrão não dispara workflow | Passar o secret `actions-bot-private-key`; no PR parado, draft e pronto de novo |
| `Result` continua vermelho depois de aceitar snapshots | O aceite não mudou nenhum arquivo, então não há commit novo | *Re-run failed jobs* |
| PR esperando `pipeline / Result` | A branch não tem o `pr.yml` com o job `pipeline`, ou o PR está em draft | Trazer a base para a branch, ou passar o PR para pronto |
