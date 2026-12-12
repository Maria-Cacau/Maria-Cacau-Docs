# Maria Cacau — Docs

Fonte única da documentação genérica dos repositórios da Maria Cacau: arquitetura, decisões e
padrões de código. Os outros repositórios e as skills do
[`Maria-Cacau-AI`](https://github.com/Maria-Cacau/Maria-Cacau-AI) apontam para cá.

## Regras

- **Cada regra tem um documento dono só, aqui** — a origem antiga vira link, nunca cópia
- Só Markdown: sem código, sem wiki e sem publicação automática por enquanto
- Documentação de um módulo específico fica no próprio módulo (ex.: a Wiki do
  [`MC-DesignSystem`](https://github.com/Maria-Cacau/MC-DesignSystem/wiki))

## Validação

| Workflow | O que confere |
|---|---|
| `docs-ci` | Links relativos e âncoras de título (lychee, offline) e markdownlint |
| `pre-merge` | Título do PR com o card; evidência dispensada pela label `no-evidence` |
| `workflow-audit` | Os próprios workflows |

## Como contribuir

Segue o [padrão da organização](https://github.com/Maria-Cacau/.github/blob/main/.github/CONTRIBUTING.md):
branch `docs/<nome>` a partir da `main`, PR com o título `[KTK-<n>] Docs - <texto>` e as labels
`documentation` e `no-evidence`.
