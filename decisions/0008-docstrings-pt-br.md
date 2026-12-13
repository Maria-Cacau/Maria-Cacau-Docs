# 0008 — Docstrings em pt-BR, inspiradas na Apple

- **Status:** aceita

## Contexto

O pacote é público e precisa de API documentada; o time lê em português.

## Decisão

Docstrings em pt-BR com identificadores em inglês, no estilo da documentação da Apple, e PEP 257 na forma. As regras
vivem em [`code/language.md`](../code/language.md).

## Consequências

- Todo item público tem docstring, e a ferramenta barra o que faltar.
- Regras detalhadas de docstring do design system estão na
  [Wiki do `MC-DesignSystem`](https://github.com/Maria-Cacau/MC-DesignSystem/wiki).
