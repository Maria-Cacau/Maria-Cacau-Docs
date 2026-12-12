# Clean Architecture — Maria Cacau

> Decisões e padrões fechados de arquitetura para o projeto (PyQt6 + Python).
> Não reabrir sem motivo claro.
> Estudo exploratório que originou essas decisões: [`pocs/architecture/pre-study.md`](https://github.com/Maria-Cacau/Maria-Cacau-Study/blob/main/pocs/architecture/pre-study.md).
> Convenções de código (signals, contratos, DTOs, ErrorModel, imports, nomeação de arquivo):
> [`../../code/conventions.md`](../../code/conventions.md).

---

## Contexto do Projeto

App desktop PyQt6 + Python para a loja Maria Cacau. Lê dados de uma planilha Google Sheets e
exibe resumos operacionais (entregas do dia, produtos por período, validação de CPF, etc.).
Objetivo final: substituir o acesso direto à planilha por um backend FastAPI remoto (Railway) —
por ora o backend roda in-process (ver [`backend/local-integration.md`](../../backend/local-integration.md)). Motivação e
plano completo dessa migração futura (banco de dados, telas prioritárias, abordagem incremental):
[`demandas/database-migration-planning.md`](https://github.com/Maria-Cacau/Maria-Cacau-Study/blob/main/demandas/database-migration-planning.md).

**Tech stack:** Python 3.13 · PyQt6 · pandas · matplotlib + seaborn (gráficos) · gspread + google-auth
(Google Sheets) · Nuitka (empacotamento, gera `.exe`/`.app`) · direnv + venv (ambiente).

**Telas do app:** Produtos (`summary`), Entregas (`delivery`), Verificar CPF (`cpf_validation`), Enviar conversão para a Meta
(`meta_conversion`, menu Funcionalidades, desde 14/09/2026 na branch `feature/meta-front`) — ativas. Nota Fiscal e Frete — placeholders "Em breve" (não implementadas ainda). Novo Pedido —
backlog, ver [`demandas/cadastro-pedido/`](https://github.com/Maria-Cacau/Maria-Cacau-Study/tree/main/demandas/cadastro-pedido/).

Infraestrutura transversal (EventBus, storage, status bar, observability, DSChart): `app-infrastructure.md`.

---

## Isolamento de Camadas — Os Três Mundos

```mermaid
flowchart TB
    App["Aplicação (features/ + UI)<br/>conhece só HTTPRequest/HTTPResponse"]
    Backend["Backend (backend/)<br/>Flask test_client() in-process"]
    DataSource["DataSource (data_source/)<br/>Google Sheets via gspread"]

    App -- "LocalClient" --> Backend
    Backend -- "DataSourceProtocol" --> DataSource
```

- **Aplicação** não importa nada de `backend/`
- **Backend** não importa nada de `features/`
- **DataSource** não conhece Flask, não conhece features

Essa separação é o que permite trocar o backend in-process por um servidor remoto sem tocar na aplicação — ver [`backend/shared-domain-future.md`](../../backend/shared-domain-future.md).

---

## Arquitetura Geral

Baseada em Clean Architecture + MVC com signals como delegates.

```mermaid
flowchart LR
    View["View<br/>widgets + signals de domínio"]
    Controller["Controller<br/>orquestra o fluxo"]
    UseCase["UseCase<br/>regras de negócio"]
    Repository["Repository<br/>acesso a dados"]
    Data[("Data<br/>Sheets · banco · API")]

    View -- "signal de domínio" --> Controller
    Controller -- "chama" --> UseCase
    UseCase -- "consulta" --> Repository
    Repository --> Data
    Controller -. "atualiza" .-> View
```

### Responsabilidades

| Camada | Responsabilidade |
|---|---|
| View | Cria widgets, emite signals de domínio, zero lógica |
| Controller | Conecta signals, orquestra fluxo, chama UseCases |
| UseCase | Regras de negócio, filtros, transformações |
| Repository | Acesso a dados (Sheets, banco, API) sem regra de negócio |

### Regra de ouro

O Controller é **mandatório** — sem ele, o View vira um God Object.

---

## Estrutura de Pastas por Feature

```
feature/
├── domain/          # models.py · use_case.py · signals.py · events.py
├── data/            # apis.py · mapper.py · repository.py  ← só se tiver chamada de rede
└── presentation/    # view.py · viewmodel.py · controller.py
```

**Regras rápidas:**
- `domain/` é o centro — as outras camadas importam daqui, nunca uma da outra
- `data/` só existe se a feature faz chamada ao backend; features locais não têm essa camada
- `view.py` expõe `pyqtSignal` com nome de domínio e uma `@property view_title -> str`
- `view.py` **não** abre dialogs nem faz decisões — só emite signals puros
- `controller.py` cola tudo: abre dialogs, conecta signals da view ao viewmodel e signals do domínio de volta à view
- `viewmodel.py` usa `ThreadPoolExecutor` só se houver I/O (chamada de rede); validação local é síncrona
- `events.py` define `FeatureEvents(Enum)` — os valores de log ficam aqui, não no `AppEvent` global
- Models de domínio têm sufixo `Model` (ex: `SheetModel`) para distinguir no uso

**Views com sub-views:**
- Quando uma feature tem mais de uma view (ex: menu + dialog), criar `presentation/view/` como pasta
- Cada view é um arquivo separado dentro de `view/`
- O controller instancia e gerencia as duas views
- Padrão interno de cada view: `_setup_ui() → _setup_components() + _setup_layout()`

**Features vs Sub-features:**
- Features independentes do fluxo de `home/` vivem em `features/<nome>/` (ex: `features/auth/`, `features/sheets/`)
- Sub-features da janela principal vivem em `features/home/sub_features/<nome>/`
- Código reaproveitado por mais de uma feature vive em `features/_shared/` (ex: `ErrorMapper`, que converte o corpo de erro do backend em `ErrorModel`). Só entra ali quando existe mais de um consumidor de verdade — model de uma feature só fica na feature

O `__init__.py` de cada feature exporta apenas o Controller — o View é detalhe interno.

**Convenção de underscores:** dentro de um módulo, arquivos com `_` prefixado (ex: `_client.py`, `_config.py`) são internos — só o que está exportado no `__init__.py` do módulo é API pública. Arquivos sem underscore (ex: `api.py`) são a interface pública principal do módulo.

---

## Modularização Python

| Conceito | Python |
|---|---|
| Namespace | módulo (arquivo `.py`) |
| API pública | o que está exportado no `__init__.py` |
| Funções utilitárias | funções soltas no módulo, não classes com `@staticmethod` |
| Interface | `Protocol` ou `ABC` |
| DTO | `@dataclass` |

---

## Regras de Dependência entre Módulos

| Módulo | Pode importar de |
|---|---|
| `design_system/` | `assets/` apenas — zero dependência de `core` ou `features` |
| `core/` | `design_system/` (permitido após PR #39) |
| `features/` | `core/`, `design_system/`, `assets/` |
| `backend/` | `core/storage` apenas (isolamento total) |

---

## Referências

- [`../../code/conventions.md`](../../code/conventions.md) — signals como delegates, contratos de camada (ABC/Protocol), DTOs, ErrorModel, imports internos, nomeação de arquivo
- `app-infrastructure.md` — EventBus, storage, status bar, observability, DSChart, fonte única de verdade
- [`pocs/architecture/pre-study.md`](https://github.com/Maria-Cacau/Maria-Cacau-Study/blob/main/pocs/architecture/pre-study.md) — estudo comparativo iOS/Swift → PyQt/Python (origem destas decisões)
- [`backend/overview.md`](../../backend/overview.md) — referência técnica do módulo backend
- [`demandas/design-system/decisoes/arquitetura/module-architecture.md`](https://github.com/Maria-Cacau/Maria-Cacau-Study/blob/main/demandas/design-system/decisoes/arquitetura/module-architecture.md) — organização do módulo `design_system/`
- [`demandas/feature-migration.md`](https://github.com/Maria-Cacau/Maria-Cacau-Study/blob/main/demandas/feature-migration.md) — histórico e status da migração das features para este padrão
- [`demandas/README.md`](https://github.com/Maria-Cacau/Maria-Cacau-Study/blob/main/demandas/README.md) — roadmap macro do projeto e status de todas as demandas
- [`demandas/cadastro-pedido/study/`](https://github.com/Maria-Cacau/Maria-Cacau-Study/tree/main/demandas/cadastro-pedido/study/) — análise da planilha e design da feature Novo Pedido
