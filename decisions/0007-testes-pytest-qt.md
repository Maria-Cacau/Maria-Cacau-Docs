# 0007 — Testes com pytest + pytest-qt

- **Status:** aceita

## Contexto

Widgets Qt precisam de `QApplication` e de interação simulada, que o `unittest` puro não oferece de forma prática.

## Decisão

pytest + pytest-qt, por causa do `qtbot`. As regras de escrita dos testes vivem em [`code/testing.md`](../code/testing.md).

## Consequências

- Interação com widgets fica simples via `qtbot`.
- Os testes seguem um único padrão, mantido num só documento.
