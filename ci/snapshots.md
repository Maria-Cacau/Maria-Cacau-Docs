# Snapshots

Os testes de UI desenham cada componente e comparam com a imagem de referência guardada no repositório. O funcionamento
geral (comentário, prova, contrato do relatório) está na
[wiki do KingsActions](https://github.com/Kings-Platform/KingsActions/wiki/UI-snapshot-tests); aqui, o que é da Maria
Cacau.

| Workflow | Quando |
| --- | --- |
| `ui-snapshot` | É o job `Snapshot` do [pipeline de módulo](pipeline-pr.md#módulo-python) |
| `ui-snapshot-accept` | Arquivo próprio do repositório: roda quando uma pessoa marca o checkbox |

## O que o `Snapshot` encontra

| Encontra | Job | Depois |
| --- | --- | --- |
| Tudo igual | Verde | Um comentário que ainda pedia aceite passa a dizer que não há diferenças |
| Só imagens novas | Verde | O bot gera, prova com uma segunda execução, commita, põe a label `new-components` e comenta. O commit dispara o pipeline de novo |
| Imagem alterada ou com erro | Vermelho | Comentário com antes, depois, diferença e o checkbox. `Result` vermelho até alguém aceitar |
| Nenhum arquivo de teste de snapshot | Verde | Nada roda |
| PR de fork | Vermelho se houver imagem nova ou alterada | Só compara; nada é commitado nem comentado |

Imagens que não ficaram iguais também saem no artefato `ui-snapshot`, por 7 dias.

## Aceitar

Marcar o checkbox do comentário fixo. O bot regenera as imagens, prova com uma segunda execução e commita; o pipeline
roda inteiro no commit novo.

- Só quem tem permissão de escrita dispara: o aceite roda o código de teste da branch com o token do bot
- Não roda em PR de fork nem em PR cuja branch é `main`, `develop` ou `epic/**`. Num PR de épica, as imagens são
  aceitas nos PRs que entram nela
- Diferença que o PR não quis causar não se aceita: corrige-se a causa
  ([como decidir](https://github.com/Kings-Platform/KingsActions/wiki/UI-snapshot-tests#when-to-accept))
- Aceite que não muda nada, ou commit sem checks: [o check que não chega](checks-vermelhos.md#o-check-que-não-chega)

| Label | Efeito |
| --- | --- |
| `snapshots:accept` | Aceita os ids do comentário |
| `snapshots:all` | Regenera todas as imagens |
| `new-components` | Posta pelo bot quando o PR só trouxe imagens novas; não aceita nada |

As duas primeiras só funcionam se o `ui-snapshot-accept.yml` escutar `pull_request: labeled`, e aí cada label posta no
PR vira uma execução. O `MC-DesignSystem` não escuta: lá, só o checkbox.

## Workflow de aceite

```yaml
name: ui-snapshot-accept

on:
  issue_comment:  # zizmor: ignore[dangerous-triggers]
    types: [edited]

permissions: {}

jobs:
  accept:
    if: ${{ github.event.issue.pull_request }}
    permissions:
      contents: write
      pull-requests: write
      issues: write
    uses: Maria-Cacau/Maria-Cacau-Actions/.github/workflows/ui-snapshot-accept.yml@v3
    with:
      qt-platform: windows
    secrets:
      actions-bot-private-key: ${{ secrets.KINGS_ACTIONS_BOT_PRIVATE_KEY }}
```

O GitHub sempre roda o arquivo da `main` nesse evento: sem ele na `main`, o checkbox não faz nada. A plataforma
precisa ser a mesma do `snapshot-qt-platform` do `pr.yml`.

## Ambiente

As imagens dependem do sistema e das fontes, por isso o runner é fixo (`windows-2025`) e as fontes são conferidas
antes dos testes.

| `qt-platform` | Como desenha |
| --- | --- |
| `offscreen` (padrão) | Sem janela, igual em qualquer lugar |
| `windows` (`MC-DesignSystem`) | Estilo nativo, com as margens que fazem um componente perder pixels numa célula de tabela |

Trocar a plataforma exige aceitar todas as imagens de novo.

## O que o repositório precisa ter

O marker `snapshot` e as opções `--snapshot-report`, `--snapshot-ids` e `--regen-all` no pytest. Os comandos que
rodam, com os valores padrão:

```bash
# preparar; o export se repete antes de cada comando, porque cada um roda num passo
export QT_QPA_PLATFORM=offscreen QT_SCALE_FACTOR=1 QT_ENABLE_HIGHDPI_SCALING=0 QT_FONT_DPI=96 PYTHONHASHSEED=0
export QT_QPA_FONTDIR=C:/Windows/Fonts   # só no Windows com offscreen
pip install -e ".[test]"
python -m tests.support.snapshot --fonts

# comparar; com SNAPSHOT_IDS definido, só esses ids
pytest -m "snapshot" tests/snapshots/test_snapshots.py --basetemp=snapshot-tmp -p no:cacheprovider --snapshot-report=snapshot-report.json ${SNAPSHOT_IDS:+--snapshot-ids="$SNAPSHOT_IDS"}

# regenerar; com SNAPSHOT_MODE=all, todas as imagens e sem --snapshot-ids
pytest -m "snapshot" tests/snapshots/test_snapshots.py --snapshot-ids="$SNAPSHOT_IDS" --regen-all --basetemp=snapshot-tmp -p no:cacheprovider
```

> [!WARNING]
> Os inputs viram linha de comando executada com `eval`. Por isso passam por uma lista de caracteres permitidos: letras,
> dígitos e alguns símbolos por input, descritos no
> [catálogo](https://maria-cacau.github.io/Maria-Cacau-Actions/workflows/ui-snapshot.html). Um caractere fora dela
> (`;`, `&`, `|`, `$`, aspas, quebra de linha) falha o job antes de qualquer comando.

## O que depende de nome

| Peça | Como é encontrada |
| --- | --- |
| Comentário fixo | Marcador `<!-- ui-snapshot -->` escrito pelo bot |
| Imagens do comentário | Branch órfã `snapshots-preview`, pasta `<pr>/<run>/<id>/` |
| Commit das imagens | Só a pasta `tests/snapshots` (input `snapshot-baselines`) |
