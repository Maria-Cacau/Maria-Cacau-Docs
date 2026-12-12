# 0008 — Docstrings em pt-BR, inspiradas na Apple

- **Data:** 2026-12-12
- **Status:** aceita

## Contexto

O pacote é público e precisa de API documentada; o time lê em português.

## Decisão

Docstrings em pt-BR (identificadores em inglês), no estilo da documentação da Apple — resumo de uma linha, discussão curta, exemplo só nos tipos principais — e PEP 257 na forma. Padrão em [`code/language.md`](../code/language.md).

## Consequências

- Docstring obrigatória em todo item público.
- Seções `Args:`/`Returns:`/`Raises:` só quando a prosa não dá conta, com palavras-chave em inglês.
- Regras detalhadas de docstring do design system (membros de enum, overrides Qt, configuração do `ruff`) estão na [Wiki do `MC-DesignSystem`](https://github.com/Maria-Cacau/MC-DesignSystem/wiki).
