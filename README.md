# Maria Cacau — Docs

Fonte única da documentação genérica dos repositórios da Maria Cacau: arquitetura, decisões e
padrões de código. Os outros repositórios e as skills do
[`Maria-Cacau-AI`](https://github.com/Maria-Cacau/Maria-Cacau-AI) apontam para cá.

## Índice

Comece por [Arquitetura](#arquitetura) para a estrutura do sistema e por [Código](#código) para
a escrita. Decisão fechada não se reabre sem motivo claro — mudança é uma decisão nova, com
argumento novo. Progresso e status de trabalho não moram aqui: vivem nas demandas do
[`Maria-Cacau-Study`](https://github.com/Maria-Cacau/Maria-Cacau-Study/blob/main/demandas/README.md).

### Arquitetura

#### Clean Architecture

| Documento | O que fecha |
|---|---|
| [`overview.md`](architecture/clean-architecture/overview.md) | A visão geral: camadas, pastas e regras de dependência do projeto (PyQt6 + Python). **Começar por aqui** |
| [`app-infrastructure.md`](architecture/clean-architecture/app-infrastructure.md) | Infraestrutura da aplicação: sessão, bus de eventos, inicialização |

#### Networking

| Documento | O que fecha |
|---|---|
| [`overview.md`](architecture/networking/overview.md) | O módulo `core/network/` como ele é hoje |
| [`network-backlog.md`](architecture/networking/network-backlog.md) | Pontos de extensão futuros e um passo de setup ainda não aplicado |

### Backend

| Documento | O que fecha |
|---|---|
| [`overview.md`](backend/overview.md) | Arquitetura do módulo `backend/`: rotas, padrões, estrutura. **Começar por aqui** |
| [`local-integration.md`](backend/local-integration.md) | Como o backend in-process conversa com a camada de network, via `LocalClient` |
| [`routes-decision.md`](backend/routes-decision.md) | Por que o roteamento é Flask com `test_client()` — e por que a alternativa foi descartada |
| [`shared-domain-future.md`](backend/shared-domain-future.md) | **Não implementar agora.** Decisão arquitetural futura, com o gatilho de quando fazer |

### Código

Convenções aplicadas em qualquer camada ou módulo, não específicas de uma arquitetura.

| Documento | O que fecha |
|---|---|
| [`conventions.md`](code/conventions.md) | Contratos de camada, DTOs, strings de UI, signals, **imports internos** e **nomeação de arquivo com `_`** |
| [`language.md`](code/language.md) | Idioma de identificadores e docstrings, comentários, enum em vez de string, prefixo `DS` |
| [`testing.md`](code/testing.md) | Padrão de testes unitários: pytest + pytest-qt, estrutura, dublês, Given/When/Then |
| [`storage-packaging-future.md`](code/storage-packaging-future.md) | **Não implementar agora.** Por que `core/storage/` não ganha pasta `types/`/`handlers/`, e o gatilho de quando isolar a plumbing interna da fachada |

### Workflow

| Documento | O que fecha |
|---|---|
| [`workflow/README.md`](workflow/README.md) | Onde vive cada regra de git flow, PR e labels |
| [`evidence.md`](workflow/evidence.md) | Evidência (EVD) de PR de código |

### Decisões

[`decisions/README.md`](decisions/README.md) indexa os ADRs genéricos.

## Como uma decisão chega aqui

Enquanto a demanda está ativa, a decisão provisória fica na pasta da demanda. **Quando a demanda
fecha, o conteúdo é exportado para cá** como padrão fechado. É essa exportação que impede este
repositório de encher de coisa que ainda pode mudar.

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
