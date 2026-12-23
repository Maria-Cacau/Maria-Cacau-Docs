# Módulo de assets

O `MC-Assets` guarda imagens e fontes em `resources/` e expõe os enums `MCImage` e `MCFont`. As regras de nome estão no
[`AGENTS.md` dele](https://github.com/Maria-Cacau/MC-Assets/blob/main/AGENTS.md); aqui, o que a CI espera e como ele é
publicado.

## Gerador

Os enums não são escritos à mão: o `scripts/generate.py` do módulo gera o `_generated.py`, que não vai para o git. O
comando é o mesmo local e na CI:

```bash
pip install fonttools==4.69.1                  # versão que a CI usa
python scripts/generate.py --language python   # escreve src/maria_cacau_assets/_generated.py
python scripts/generate.py --json              # imprime o catálogo, sem linguagem
```

A action [`assets-generate`](https://maria-cacau.github.io/Maria-Cacau-Actions/actions/assets-generate.html) não
conhece as regras de nome, só o contrato:

| Opção | Contrato |
| --- | --- |
| `--language <nome>` | Escreve o código da linguagem e sai com erro se o catálogo for inválido |
| `--json` | Imprime o catálogo. Opcional: sem ele, a saída `catalog` da action fica vazia |

Cada linguagem é uma chamada: uma geração Swift roda num job paralelo com `language: swift`.

### Erros do gerador

| Erro | Causa |
| --- | --- |
| `does not convert to a valid identifier` | O nome do arquivo não vira um nome de enum válido |
| `is produced by more than one file` | Dois arquivos dão o mesmo caso |
| `expected exactly one font file` | A pasta da família em `resources/fonts/` não tem exatamente um arquivo de fonte |
| `the font has no family name` | O arquivo da fonte não traz o nome da família |

## Release

No push da `main`, o `assets-release` segue as mesmas regras da [release de módulo](release-modulo.md): tipo do título
do PR, tag sem prefixo, job do PyPI no repositório.

```mermaid
flowchart LR
  C["ci (assets-ci)"] --> R["release (tag e GitHub Release)"] --> G["generate-python (código e pacote)"] --> D["deploy (PyPI)"]
```

O `generate-python` gera o código a partir da tag, monta o pacote, anexa à release e o envia como artefato
`python-dist`.

```yaml
name: release

on:
  push:
    branches: [main]

permissions: {}

jobs:
  release:
    permissions:
      contents: write
      pull-requests: read
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/assets-release.yml@v3
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}

  deploy:
    needs: release
    if: needs.release.outputs.released == 'true'
    runs-on: ubuntu-latest
    environment:
      name: pypi
      url: https://pypi.org/project/maria-cacau-assets/${{ needs.release.outputs.version }}
    concurrency:
      group: pypi-deploy
      cancel-in-progress: false
    permissions:
      id-token: write
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: python-dist
          path: dist
      - uses: pypa/gh-action-pypi-publish@7245906fb61fa33a13554f9d5fb856fe61758086  # v1.14.3
        with:
          skip-existing: true
```
