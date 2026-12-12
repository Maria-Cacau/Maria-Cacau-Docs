# 0010 — Fluxo de branches: épica com merge commit, main só squash

- **Status:** aceita

## Contexto

Versões MAJOR juntam vários PRs que precisam ser revisados um a um sem poluir a `main`.

## Decisão

Trabalho MAJOR vive numa `epic/<nome>`; PRs para a épica entram com merge commit e PRs para a `main` entram só com squash. O fluxo completo está no [`CONTRIBUTING.md` da organização](https://github.com/Maria-Cacau/.github/blob/main/.github/CONTRIBUTING.md).

## Consequências

- A épica preserva o histórico de cada PR.
- A `main` tem um commit por entrega, com o título do PR.
