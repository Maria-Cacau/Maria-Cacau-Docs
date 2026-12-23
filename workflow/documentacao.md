# Documentação

Como as regras da Maria Cacau são escritas e mantidas neste repositório.

## Onde cada coisa mora

- **Cada regra tem um documento dono só, aqui.** Nos outros lugares vira link, nunca cópia
- Documentação de outros módulos fica no próprio módulo (ex.: a Wiki do
  [`MC-DesignSystem`](https://github.com/Maria-Cacau/MC-DesignSystem/wiki))
- **Futuro, backlog e andamento ficam nos cards do Notion, não aqui**

## Como escrever

- Só Markdown, escrito no presente: sem histórico, sem datas, sem nomes de pessoas
- Decisão fechada não se reabre sem motivo claro: mudança é uma decisão nova, com argumento novo

## Como abrir o PR

Segue o [fluxo de git](git.md), com estes valores:

| Parte | Valor |
| --- | --- |
| Branch | `docs/<nome>`, a partir da `main` |
| Título | `[KTK-<n>][NONE] Docs - <texto>` |
| Labels | `documentation` e `no-evidence` |

O PR pronto para review confere os links entre as páginas, as âncoras de título e o Markdown. Os casos de `evals/`
testam se uma IA acha a resposta lendo só este repositório; o resultado é informativo.
