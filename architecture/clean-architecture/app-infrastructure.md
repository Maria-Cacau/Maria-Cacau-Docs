# Infraestrutura da Aplicação

> Migrado e corrigido a partir de `.ai/architecture.md` (repo `Maria-Cacau-App`) em 23/08/2026 —
> aquele arquivo cobria arquitetura de projeto, não só o repo, então centralizou aqui. Corrigido
> contra o código real onde divergia (backend não está mais "em desenvolvimento", `nota_fiscal`
> e `shipping_rate` foram removidas, não migradas).
> Visão geral de camadas: [`overview.md`](overview.md). Convenções de código:
> [`../../code/conventions.md`](../../code/conventions.md).

---

## Camada de Storage (`core/storage/`)

| Classe | Backend | Uso |
|---|---|---|
| `StorageHandler[T]` | — | ABC com `save / retrieve / delete / clean_all` |
| `SecurityStorage` | Arquivo `~/.mariacacau/<key>.credential` (chmod 600) | Credenciais da Service Account |
| `CacheStorage` | JSON em `~/.mariacacau/` | Planilhas salvas (`sheets.json`) |

`features/auth` usa `SecurityStorage` com chave `"google-credentials"` para persistir o JSON da Service Account.
`features/sheets` usa `CacheStorage` para persistir a lista de planilhas conectadas (`[{nome, sheet_id}]`).

> **Motivação:** o Windows Credential Manager tem limite de ~1280 chars (UTF-16LE). O JSON de
> Service Account do Google tem ~2400–2800 chars, estourando esse limite com erro 1783. A solução
> foi um arquivo protegido por permissões do filesystem, cross-platform e sem limite de tamanho —
> substituiu o uso de `keyring` (keychain do SO) usado numa versão anterior do app.

---

## EventBus (`core/bus.py`)

Todos os signals globais do app vivem no singleton `bus` (`_EventBus(QObject)`). Viewmodels/repositories emitem; controllers e a status bar subscrevem. Errors de feature (ex: `AuthSignals.error`, `SheetsSignals.error`) continuam locais — são específicos de cada feature e não precisam de visibilidade global.

| Grupo | Signals |
|---|---|
| App | `app_init_finished` |
| Auth | `credentials_configured`, `credentials_cleared` |
| Sheets | `sheet_connected(obj)`, `sheet_selected(obj)`, `sheet_renamed(obj)`, `sheet_removed(obj)` |
| Requests | `request_started(obj)`, `request_finished(obj)` |

`request_started` / `request_finished` são emitidos nos **repositories**, antes e depois da chamada HTTP (em `finally`, garante decremento mesmo em erro).

---

## Status Bar (`features/status_bar/`)

Feature própria (`domain/` + `presentation/`, sem `data/`) — barra fixa na base da janela, reativa a signals do `bus`. Não migrada de nenhuma versão flat anterior, já nasceu no padrão Clean Arch.

### Estados (`StatusBarState`)

| Estado | Cor | Condição |
|---|---|---|
| `NO_CREDENTIALS` | Amarelo `#A07800` | Credenciais não configuradas |
| `NO_SHEET` | Amarelo `#A07800` | Credenciais OK, nenhuma planilha selecionada |
| `CONNECTED` | Verde `#388e3c` | Credenciais + planilha conectada |
| `BUSY` | Laranja `#C27D18` | Pelo menos uma requisição em andamento |

### Fluxo de signals

| Signal | Efeito na barra |
|---|---|
| `app_init_finished` | Lê `session` e define estado inicial |
| `credentials_configured` | → `NO_SHEET` |
| `credentials_cleared` | → `NO_CREDENTIALS`, reseta contador de busy |
| `sheet_connected` / `sheet_selected` | → `CONNECTED` com nome e id da planilha |
| `sheet_removed` | → `NO_SHEET` (se a planilha removida era a ativa) |
| `request_started` | Incrementa `_busy_count`; se chegar a 1 → `BUSY` |
| `request_finished` | Decrementa `_busy_count`; se chegar a 0 → restaura estado base |

O `_busy_count` suporta múltiplas requisições simultâneas: a cor laranja persiste enquanto qualquer req estiver em andamento.

---

## Observabilidade (`core/observability.py`)

Singleton `observability` com enum `AppEvent`. Cobre eventos de nível de aplicação (início/fim, ações de usuário). Requests HTTP têm observabilidade própria em `core/network/_observability.py` (`NetworkEvent` + `track()`) — ver [`architecture/networking/overview.md`](../networking/overview.md).

| Evento | Extra kwargs | Quando |
|---|---|---|
| `APP_START` | — | App inicializado |
| `APP_CLOSE` | — | Janela fechada (`closeEvent`) |
| `QUERY_ENTREGAS` | `date=`, `duration_s=` | Consulta de entregas com sucesso |
| `QUERY_PRODUTOS` | `start=`, `end=`, `duration_s=` | Consulta de produtos com sucesso |
| `CERT_SET` | — | Certificado configurado com sucesso |
| `CERT_CLEAR` | — | Certificado removido |
| `SHEET_ADD` | `name=`, `sheet_id=` | Planilha conectada e salva |
| `SHEET_SELECT` | `name=`, `sheet_id=` | Planilha existente selecionada |
| `BTN_COPY` | `feature=` | Botão Copiar clicado (entregas ou produtos) |
| `PREWARM_DONE` | `duration_s=` | Pré-aquecimento OAuth + TLS concluído |
| `ERROR` | `msg=`, `where=` (opcional), `duration_s=` (opcional) | Qualquer exceção capturada |

Saída: `~/.mariacacau/logs.log` (append-only, formato `YYYY-MM-DD HH:MM:SS  LEVEL  mensagem`).

Para adicionar um novo evento: acrescentar valor ao `AppEvent` e chamar `observability.log(AppEvent.NOVO, ...)`.

---

## Threading

Padrão adotado em todas as features migradas: `ThreadPoolExecutor(max_workers=1)` no `ViewModel`. Operações com I/O (chamadas ao backend) rodam em background; o resultado volta pra main thread via `pyqtSignal`. Operações de cache local (leitura de JSON) são síncronas — sem thread.

---

## Gráficos (`DSChart`)

Componente `design_system/components/chart/` — widget reutilizável baseado em `matplotlib` + `seaborn`, embutido diretamente nas views via Qt.

| Símbolo | Descrição |
|---|---|
| `DSChartType` | Enum `BAR` / `PIE` — tipo de visualização |
| `DSChart` | `QWidget` com `FigureCanvasQTAgg` dentro de `QScrollArea` |
| `update_data(data, title)` | Alimenta o gráfico com dados novos e re-renderiza |
| `clear()` | Limpa a figura e renderiza estado vazio — chamado em `prepare_to_fetch()` |
| `set_type(DSChartType)` | Troca o tipo sem precisar repassar os dados |
| `copy_to_clipboard()` | Exporta o gráfico como PNG para a área de transferência (150 dpi) |
| `save_to_file()` | Salva como PNG ou SVG via diálogo de arquivo |

**Scroll horizontal**: para gráficos de barras com muitos itens, o canvas é redimensionado via `canvas.resize(n * 22px, viewport_h)` — se ultrapassar o viewport, a barra de scroll cinza aparece automaticamente.

**Paleta**: barras usam `YlOrBr` invertido (marrom escuro nas maiores quantidades); pizza usa `Set2`. Labels de pizza com >10 fatias vão para legenda lateral.

**Uso nas views**: `summary/presentation/view.py` usa `DSChart(DSChartType.BAR)` com `DSComboBox` pra alternar pra pizza; `delivery/presentation/view.py` usa `DSChart(DSChartType.PIE)` fixo (modalidades de entrega).

---

## Assets (`asset()`)

Qualquer path de asset deve ser resolvido via `asset('images/foo.png')` de `maria_cacau/__init__.py`. Internamente usa `Path(__file__).parent / 'assets' / relative_path`, garantindo resolução correta tanto em dev quanto no `.exe` compilado pelo Nuitka.

---

## Fonte Única de Verdade

| O quê | Onde |
|---|---|
| Versão, ano e empresa | `pyproject.toml` (`[project]` e `[tool.maria-cacau]`) |
| Metadados do app (nome exibido, copyright, ícones) | `maria_cacau/__init__.py` (lê do `pyproject.toml`) |
| Textos de UI | `maria_cacau/assets/strings.py` |
| Erros de aplicação | `maria_cacau/core/error/` (`errors.py` = `AppError`/constantes legadas; `models.py` = `ErrorModel`) |
| Paths de assets | `asset()` em `maria_cacau/__init__.py` |

> `AppError`/constantes (`A001`, etc.) em `core/error/errors.py` são um sistema mais antigo, hoje sem
> uso ativo nas features migradas — o padrão atual é `ErrorModel` (ver
> [`../../code/conventions.md`](../../code/conventions.md)). Não remover
> ainda sem confirmar que nenhum código legado depende dele.
