# Versões travadas

Com um `uv.lock` na raiz do repositório, os `pip install` da CI usam as versões do lock. Sem o arquivo, nada muda.
Quem faz isso é a action [`python-lock`](https://kings-platform.github.io/KingsActions/actions/python-lock.html) do
KingsActions.

| Onde | Usa o lock |
| --- | --- |
| `Tests` do módulo e do app, `Python` do assets | Sim |
| Snapshot de telas | Sim |
| Dev release e distribuição do app | Sim, na instalação e no executável |
| `scripts/build.sh` e `scripts/build.bat` do app, na máquina de quem desenvolve | Sim |
| `Lint` | Não: a versão da ferramenta é a do input |
| Site, release e dev release de módulo | Não: instalam dentro de workflows do KingsActions |
| Instalador da regressão | Não: instala do `pyproject.toml` |
| `Docs` do app, motor da regressão | Não: cada um tem o próprio arquivo de versões |
| Pacote do `assets-release` | Não: usa as versões fixadas no gerador e no build |

Pacote que não está no lock, ou que o lock busca do git, instala sem limite.

## Mudou uma dependência

Rodar `uv lock` depois de alterar o `pyproject.toml` e commitar o `uv.lock` no mesmo PR. O release do app
sobe a própria versão nos dois arquivos sozinho.

## Falhas

| Erro | O que fazer |
| --- | --- |
| Passo `python-lock` vermelho | A mensagem diz a causa. A mais comum: o `pyproject.toml` mudou e o lock não. Rodar `uv lock` e commitar o `uv.lock` |
| `ResolutionImpossible` ao instalar uma ferramenta | O lock tem outra versão de uma ferramenta que a CI fixa (o `build`, por exemplo). Deixar as duas iguais |

O pacote publicado não usa o lock: quem instala segue o `pyproject.toml`. Para atualizar todas as versões, rode
`uv lock --upgrade`.
