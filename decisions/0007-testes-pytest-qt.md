# 0007 — Testes com pytest + pytest-qt

- **Data:** 2026-12-12
- **Status:** aceita

## Contexto

O padrão de testes da casa vem do `unittest`, mas widgets Qt precisam de `QApplication` e de interação simulada.

## Decisão

pytest + pytest-qt (exceção aceita por causa do `qtbot`), com Given/When/Then em todo teste e mocks/spies públicos em `tests/mocks/`. Regras em [`code/testing.md`](../code/testing.md).

## Consequências

- Interação com widgets fica simples via `qtbot`.
- Dublês reaproveitados entre arquivos, sem duplicata.
