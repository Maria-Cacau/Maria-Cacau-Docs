# Maria Cacau — Docs

Fonte única de arquitetura, padrões de código, decisões e fluxo de trabalho dos repositórios da Maria Cacau, e da
documentação dos módulos do app. Os outros repositórios e as skills do
[`Maria-Cacau-AI`](https://github.com/Maria-Cacau/Maria-Cacau-AI) apontam para cá.

## Índice

Comece por [Arquitetura](#arquitetura) para a estrutura do sistema e por [Código](#código) para a escrita. Decisão
fechada não se reabre sem motivo claro —
mudança é uma decisão nova, com argumento novo.

### Arquitetura

#### Clean Architecture

| Documento | O que fecha |
| --- | --- |
| [`overview.md`](architecture/clean-architecture/overview.md) | Camadas, pastas e regras de dependência do app (PyQt6 + Python), com a tabela única de dependências. **Começar por aqui** |
| [`app-infrastructure.md`](architecture/clean-architecture/app-infrastructure.md) | Infraestrutura da aplicação: storage, bus de eventos, status bar, observabilidade |

#### Networking

| Documento | O que fecha |
| --- | --- |
| [`overview.md`](architecture/networking/overview.md) | O módulo `core/network/` |

### Backend

| Documento | O que fecha |
| --- | --- |
| [`overview.md`](backend/overview.md) | O padrão do back: camadas, estrutura de uma feature, erros, serviço externo e testes. **Começar por aqui** |
| [`features.md`](backend/features.md) | O que cada feature do back tem de diferente do padrão |
| [`data-source.md`](backend/data-source.md) | Leitura, escrita e cota da planilha |
| [`local-integration.md`](backend/local-integration.md) | Como o app usa o pacote do back: montagem, credenciais e troca de versão |
| [`routes-decision.md`](backend/routes-decision.md) | Por que o roteamento é Flask com `test_client()` |

### Código

Convenções aplicadas em qualquer camada ou módulo, não específicas de uma arquitetura.

| Documento | O que fecha |
| --- | --- |
| [`conventions.md`](code/conventions.md) | Contratos de camada, DTOs, strings de UI, signals, **imports internos** e **nomeação de arquivo com `_`** |
| [`language.md`](code/language.md) | Idioma de identificadores e docstrings, comentários, enum em vez de string, prefixo `DS` |
| [`testing.md`](code/testing.md) | Padrão de testes unitários: pytest + pytest-qt, estrutura, dublês, Given/When/Then |

### Workflow

| Documento | O que fecha |
| --- | --- |
| [`workflow/README.md`](workflow/README.md) | Onde vive cada regra de git flow, PR e labels |
| [`epic.md`](workflow/epic.md) | Como descrever um épico no Notion e o PR dele |
| [`backend-endpoint.md`](workflow/backend-endpoint.md) | Como um endpoint de back sai do card: arquitetura e payload aprovados antes do código |
| [`evidence.md`](workflow/evidence.md) | Evidência (EVD) de PR de código, e o formato do antes e depois |

### CI

| Documento | O que fecha |
| --- | --- |
| [`ci/README.md`](ci/README.md) | Índice da CI: pipelines de PR, releases, snapshots, regressão, bot e manutenção |
| [`checks-vermelhos.md`](ci/checks-vermelhos.md) | O que deixa cada check vermelho e como resolver |

### Decisões

[`decisions/README.md`](decisions/README.md) indexa os ADRs genéricos.

## Regras

- **Cada regra tem um documento dono só, aqui** — nos outros lugares vira link, nunca cópia
- Só Markdown, escrito no presente: sem histórico, sem datas, sem nomes de pessoas
- **Futuro, backlog e andamento ficam nos cards do Notion, não aqui**
- Documentação de outros módulos fica no próprio módulo (ex.: a Wiki do
  [`MC-DesignSystem`](https://github.com/Maria-Cacau/MC-DesignSystem/wiki))

## Validação

Um PR pronto para review roda um workflow só, o `pr`, com estes jobs (em draft nada roda):

| Job | O que confere |
| --- | --- |
| `Verify` | Título do PR com o tipo de release (e o card, quando houver) e auditoria dos workflows |
| `Docs` | Links relativos e âncoras de título (lychee, offline) e markdownlint |
| `Eval` | Uma IA responde os casos de `evals/` lendo só este repo; informativo, não roda em rascunho |
| `Evidence` | Dispensada pela label `no-evidence` |
| `Result` | Verde só se os jobs acima passaram; é o único check obrigatório |
| `Self-update` | Depois do `Result`, mergeia sozinho um [PR só de CI](workflow/novo-repositorio.md#4-self-update-pr-só-de-ci-entra-sozinho); não é obrigatório |
| `actions-flow-diff` | Comenta no PR o desenho dos workflows que ele muda; não é obrigatório |

## Como contribuir

Segue o [padrão da organização](https://github.com/Maria-Cacau/.github/blob/main/.github/CONTRIBUTING.md):
branch `docs/<nome>` a partir da `main`, PR com o título `[KTK-<n>][NONE] Docs - <texto>` e as labels
`documentation` e `no-evidence`.
