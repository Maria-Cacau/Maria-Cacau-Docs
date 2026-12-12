# 0010 — Fluxo de branches: épica com merge commit, main só squash

- **Data:** 2026-12-12
- **Status:** aceita

## Contexto

Versões MAJOR juntam vários PRs que precisam ser revisados um a um sem poluir a `main`.

## Decisão

Trabalho MAJOR vive numa `epic/<nome>`; PRs para a épica entram com merge commit. Para a `main`, só squash — um commit por PR. Fluxo em [`CONTRIBUTING.md`](https://github.com/Maria-Cacau/MC-DesignSystem/blob/main/CONTRIBUTING.md#branches).

## Consequências

- A épica preserva o histórico de cada PR.
- A `main` tem um commit por entrega, com o título do PR.
