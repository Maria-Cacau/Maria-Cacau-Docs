# Maria Cacau — Docs

Fonte única dos padrões de código, decisões e fluxo de trabalho dos repositórios da Maria Cacau. Os outros repositórios e as skills do
[`Maria-Cacau-AI`](https://github.com/Maria-Cacau/Maria-Cacau-AI) apontam para cá.

## Índice

Comece por [Código](#código) para a escrita. Decisão fechada não se reabre sem motivo claro —
mudança é uma decisão nova, com argumento novo.

### Código

Convenções aplicadas em qualquer camada ou módulo, não específicas de uma arquitetura.

| Documento | O que fecha |
|---|---|
| [`conventions.md`](code/conventions.md) | Contratos de camada, DTOs, strings de UI, signals, **imports internos** e **nomeação de arquivo com `_`** |
| [`language.md`](code/language.md) | Idioma de identificadores e docstrings, comentários, enum em vez de string, prefixo `DS` |
| [`testing.md`](code/testing.md) | Padrão de testes unitários: pytest + pytest-qt, estrutura, dublês, Given/When/Then |

### Workflow

| Documento | O que fecha |
|---|---|
| [`workflow/README.md`](workflow/README.md) | Onde vive cada regra de git flow, PR e labels |
| [`evidence.md`](workflow/evidence.md) | Evidência (EVD) de PR de código |

### Decisões

[`decisions/README.md`](decisions/README.md) indexa os ADRs genéricos.

## Regras

- **Cada regra tem um documento dono só, aqui** — nos outros lugares vira link, nunca cópia
- Só Markdown, escrito no presente: sem histórico, sem datas, sem nomes de pessoas
- **Futuro, backlog e andamento ficam nos cards do Notion, não aqui**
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
