# Clean Architecture — Maria Cacau

> Camadas, pastas e regras de dependência do app (PyQt6 + Python). Não reabrir sem motivo claro.
> Convenções de código (signals, contratos, DTOs, ErrorModel, imports, nomeação de arquivo):
> [`../../code/conventions.md`](../../code/conventions.md).

---

## Contexto do Projeto

App desktop PyQt6 + Python para a loja Maria Cacau. Lê dados de uma planilha Google Sheets e
exibe resumos operacionais (produtos por período, entregas do dia) e envia a conversão de um pedido
para a Meta. O acesso à planilha passa por um backend local que roda in-process — ver
[`backend/overview.md`](../../backend/overview.md) e
[`0011`](../../decisions/0011-backend-local.md).

**Tech stack:** Python 3.13 · PyQt6 · pandas · gspread + google-auth (Google Sheets) · Nuitka
(empacotamento, gera o instalador do Windows) · direnv + venv (ambiente). Os componentes visuais vêm do pacote
`mc_designsystem` (repositório `MC-DesignSystem`), não de uma pasta do app.

**Telas do app:** uma sidebar leva a Produtos (`summary`), Entregas (`delivery`), Meta (`meta_conversion`, envio
da conversão de um pedido) e Configurações (`settings`: planilhas, certificado e ajuda). A atualização do app
(`features/updates`) tem uma seção nas Configurações e um aviso na barra de status.

Infraestrutura transversal (EventBus, storage, status bar, observability, threading):
[`app-infrastructure.md`](app-infrastructure.md).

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

- **Aplicação** (`features/`) não importa nada de `backend/`; só a composição do app instancia o `BackendServer`
- **Backend** não importa nada de `features/`
- **DataSource** não conhece Flask, não conhece features

Essa separação mantém a aplicação conhecendo só `HTTPRequest`/`HTTPResponse`, sem saber que o backend roda in-process.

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
| --- | --- |
| View | Cria widgets, emite signals de domínio, zero lógica |
| Controller | Conecta signals, orquestra fluxo, chama UseCases |
| UseCase | Regras de negócio, filtros, transformações |
| Repository | Acesso a dados (Sheets, banco, API) sem regra de negócio |

### Regra de ouro

O Controller é **mandatório** — sem ele, o View vira um God Object.

---

## Estrutura de Pastas por Feature

```text
feature/
├── domain/          # models.py · use_case.py · signals.py · events.py
├── data/            # apis.py · mapper.py · repository.py  ← só se tiver chamada de rede
└── presentation/    # view.py · viewmodel.py · controller.py
```

**Regras rápidas:**

- `domain/` é o centro: `presentation/` importa os models daqui, e o caso de uso importa o `data/` (o repository) da
  própria feature. `presentation/` e `data/` nunca importam uma da outra
- `data/` só existe se a feature faz chamada ao backend; features locais não têm essa camada
- `view.py` expõe `pyqtSignal` com nome de domínio
- `view.py` **não** abre dialogs nem faz decisões — só emite signals puros
- `controller.py` cola tudo: abre dialogs, conecta signals da view ao viewmodel e signals do domínio de volta à view
- `viewmodel.py` usa `BackgroundTasks` só se houver I/O (chamada de rede); validação local é síncrona
  ([`app-infrastructure.md`](app-infrastructure.md#threading))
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
- Código reaproveitado por mais de uma feature vive em `features/_shared/` (ex: `ErrorMapper`, que converte o corpo de
  erro do backend em `ErrorModel`). Só entra ali quando existe mais de um consumidor de verdade — model de uma feature
  só fica na feature
- `maria_cacau/shared/` (no topo do pacote, fora de `features/`) guarda o que as telas de relatório dividem (o
  `ReportControllerMixin`); `maria_cacau/testing/` guarda os dublês do ambiente de teste (`MC_ENVIRONMENT=test`)

O `__init__.py` de cada feature exporta apenas o Controller — o View é detalhe interno. Nomeação de arquivos com `_` e
imports: [`code/conventions.md`](../../code/conventions.md).

---

## Regras de Dependência entre Módulos

| Módulo | Pode importar de |
| --- | --- |
| `mc_designsystem` (pacote externo) | Não conhece o app |
| `assets/` | Nada do app |
| `core/` | `mc_designsystem`, `assets/` e, só no ramo do ambiente de teste, `testing/` |
| `shared/` | `core/`, `mc_designsystem`, `assets/` |
| `features/` | `core/`, `shared/`, `mc_designsystem`, `assets/` |
| `backend/` | de fora de `backend/`, só `core.network` (contrato `HTTPRequest`/`HTTPResponse`), `core.storage` (`CacheStorage`, `SecurityStorage`, `StorageKey`: credenciais e cache), `core.observability` (logs) e `core.environment` (escolhe o ambiente); no ramo do ambiente de teste, também `testing/` |
| `testing/` | `core.environment`, `core.storage` e `backend/` (`data_source`, `utils`), para imitar o que substitui |
| `app/` | Tudo: é a composição (instancia o `BackendServer`, abre a janela) |

Esta é a única tabela de dependências do projeto; os outros documentos linkam para cá.

---

## Referências

- [`../../code/conventions.md`](../../code/conventions.md) — signals como delegates, contratos de camada (ABC/Protocol),
  DTOs, ErrorModel, imports internos, nomeação de arquivo
- [`app-infrastructure.md`](app-infrastructure.md) — EventBus, storage, status bar, observability, threading, fonte única
  de verdade
- [`backend/overview.md`](../../backend/overview.md) — referência técnica do módulo backend
