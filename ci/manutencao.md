# Manutenção do Maria-Cacau-Actions

Para quem muda o [`Maria-Cacau-Actions`](https://github.com/Maria-Cacau/Maria-Cacau-Actions). As regras de escrita
estão no `AGENTS.md` dele.

| Caminho | O que é |
| --- | --- |
| `.github/workflows/` | Workflows que os outros repositórios chamam. Os inputs e outputs são o contrato: mudar um quebra quem usa |
| `.github/workflows/` `main.yml`, `pr.yml`, `pipeline.yml`, `title-recheck.yml` | CI do próprio repositório |
| `actions/` | As actions que só servem à Maria Cacau: geração dos assets, ajuda do app, comandos de snapshot e site de módulo |
| `tests/` | Testes dos scripts, com as mesmas pastas de `actions/` |

## Mudar um valor

- **Evidência** (base do Notion, seção, status, label): está no `evidence.yml` e no `recheck.yml`; mudar nos dois
- **Site de módulo** (`python -m docs_site`): está no job `Site` do `module-pipeline.yml` e na action
  `module-site-publish`
- **Workflow que chama outro daqui** (`evidence`, `ui-snapshot`, `self-update`): a chamada usa a tag `v3`, então a
  mudança só vale depois da release

## Versão

Trunk-based, sem `develop`. A versão vem do [título do PR](../workflow/git.md#título-do-pr); nenhum arquivo a guarda.

```mermaid
flowchart LR
  C[ci] --> R[release] --> T[deploy / tag] --> S[deploy / site]
```

| Job | O que faz |
| --- | --- |
| `ci` | O mesmo `pipeline.yml` do PR, no commit do merge |
| `release` | Lê o tipo no assunto do squash, calcula a versão sobre a última release e cria a tag (`3.11.0`) e a release |
| `deploy / tag` | Move a tag de major (`v3`), a que os repositórios usam |
| `deploy / site` | Publica o [catálogo](https://maria-cacau.github.io/Maria-Cacau-Actions/) |

- `NONE`, ou a label `no-version`, termina verde sem release, sem mover a tag e sem publicar o site
- Merge sem tipo e sem label falha o `release`, para a omissão não passar em silêncio
- O merge é squash, com a mensagem igual ao título do PR. Apagar o tipo no botão de merge falha o `release`
- Os outros repositórios usam `@v3`, nunca `@main` nem a versão exata

## Catálogo

O [Actions Atlas](https://github.com/Kings-Products/actions-atlas) monta o site a partir dos arquivos `action.yml` e
dos workflows: as `description` de inputs, outputs e secrets são o texto que aparece. Não lê o README. O comentário `#
atlas: repository` no topo do `pipeline.yml` o põe em "Repository workflows": ele tem `workflow_call`, mas só serve ao
próprio repositório.

## Validar

O PR pronto para review roda `Verify` → `Tests` → `Result`; o único check exigido é `pipeline / Result`. Local:

```bash
actionlint
zizmor --offline --min-severity high .
gitleaks git --redact --log-opts="--text --remerge-diff origin/main..HEAD" .
```

Fluxo que cria algo real (release, tag, executável) é validado no
[`Maria-Cacau-App-Sandbox`](https://github.com/Maria-Cacau/Maria-Cacau-App-Sandbox), um fork do app só para isso, com os
workflows apontados para a branch em teste.

## Testes

Os scripts shell têm testes em [bats](https://github.com/bats-core/bats-core); o Python da `docs-check`, em
`unittest`. `python` e `pip` são trocados por versões falsas que só registram as chamadas: nada é instalado.

```bash
python3 -m unittest discover -s tests/docs-check -v

git clone -q --depth 1 --branch v1.14.0 https://github.com/bats-core/bats-core.git /tmp/bats/bats-core
git clone -q --depth 1 --branch v0.3.0 https://github.com/bats-core/bats-support.git /tmp/bats/bats-support
git clone -q --depth 1 --branch v2.2.4 https://github.com/bats-core/bats-assert.git /tmp/bats/bats-assert
git clone -q --depth 1 --branch v0.4.0 https://github.com/bats-core/bats-file.git /tmp/bats/bats-file
BATS_LIB_PATH=/tmp/bats /tmp/bats/bats-core/bin/bats -r tests
```
