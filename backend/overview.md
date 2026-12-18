# Módulo Backend — Arquitetura

> Referência técnica do módulo `backend/`: arquitetura, padrões, decisões e estrutura de arquivos.

---

## Contexto

Módulo que concentra o acesso a dados e a análise: as features do app conhecem só
`HTTPRequest`/`HTTPResponse`; `SheetColumns`, `pandas.DataFrame` e a regra de dados ficam aqui. Roda
local, in-process, e é chamado pela camada de `network` (`core/network/`) — ver
[`networking/overview.md`](../architecture/networking/overview.md) e
[`0011`](../decisions/0011-backend-local.md).

**Posição no projeto:** `maria_cacau/backend/`. O que ele pode importar de fora está na tabela de
[regras de dependência](../architecture/clean-architecture/overview.md#regras-de-dependência-entre-módulos).
A credencial do Google chega pronta via `/auth`; a da Meta é lida do `core/storage`.

**Fluxo:** `features/ → LocalClient → BackendServer → Route → Service → Repository → DataSource`

---

## Arquitetura — Camadas

```text
Feature (use_case)
    │
    │  API call via LocalClient
    ▼
┌──────────┐
│  Route   │  Só HTTP: parseia params, valida conexão via before_request, chama service + mapper, devolve jsonify
└────┬─────┘
     │
     ▼
┌─────────────────┐
│ Service + Mapper │  Regra de negócio → filtra/agrupa DataFrame → monta objetos de domínio → Mapper serializa
└────────┬─────────┘
         │
         ▼
┌────────────┐
│ Repository │  Converte list[dict] → DataFrame. Único lugar que conhece SheetCols/ProductCols/PaymentCols
└─────┬──────┘
      │
      ▼
┌────────────────────────┐
│ GoogleSheetsDataSource │  Acessa a planilha. Leitura em dois passes; escrita resolvida por chave
└────────────────────────┘
```

**Regras de cada camada:**

- **Route:** zero lógica. Valida conexão via `before_request`, chama service, chama mapper, devolve `jsonify`.
- **Service:** recebe DataFrame (ou dict, na leitura por chave), aplica regras de negócio, monta objetos de domínio.
- **Mapper:** transforma resultado do service em dict JSON-ready (`dataclasses.asdict`). Fica no mesmo arquivo do
  service.
- **Repository:** recebe `list[dict]`/`dict` do data source, converte para `DataFrame` (ou usa o dict direto) com cast
  numérico das colunas do seu domínio.
- **DataSource:** acessa a planilha. Leitura com otimização de dois passes; escrita restrita a um conjunto de colunas
  conhecido, resolvendo a linha pela chave de domínio — a linha guardada de uma busca anterior só é usada depois de
  conferir a célula `PEDIDO` dela (ver "Custo de cota — cache da aba e das linhas").

---

## Estrutura de Arquivos

```text
maria_cacau/backend/
├── __init__.py
├── _server.py                      # BackendServer — Flask app + blueprints + execute()
├── data_source/
│   ├── __init__.py                 # exporta data_source, DataSourceProtocol, SheetCols, ProductCols, PaymentCols, SheetTabs, PAYMENT_SLOTS, PRODUCT_SLOTS, WRITABLE_COLS
│   ├── _google_sheets.py           # GoogleSheetsDataSource — aplica SheetNormalizer na leitura; valida WRITABLE_COLS antes de escrever
│   ├── _normalizer.py              # SheetNormalizer — corrige headers inconsistentes da planilha (PaymentCols + prod4 posicional)
│   ├── _viewmodel.py               # _SheetsViewModel — schema e aba cacheados, cache de linha por pedido (sempre conferido), prewarm, fetch/busca por chave e update_order
│   ├── _usage.py                   # ApiUsage — conta leituras/escritas na API por request (log DATA_SOURCE_API no _server.py)
│   ├── _protocol.py                # DataSourceProtocol — contrato agnóstico de fonte de dados (leitura e escrita)
│   ├── _utils.py                   # funções puras: normalize_date, normalize_order_number, to_dicts, to_ranges, date_range
│   ├── sheet_mapper.py             # SheetCols, ProductCols, PaymentCols, SheetTabs, PAYMENT_SLOTS, PRODUCT_SLOTS, WRITABLE_COLS
│   └── errors/
│       ├── _errors.py              # DataSourceError + subclasses DS01–DS22 (code, user_message, dev_message)
│       └── _handler.py             # _SheetsGuard (context managers + validações, inclui validate_writable_fields) + decorators handle_api
├── errors/
│   ├── __init__.py                 # exporta BackendError + translate()
│   ├── _errors.py                  # BackendError — contrato HTTP (code, user_message, dev_message, http_status, to_dict())
│   └── _mapper.py                  # tabela {DataSourceError → http_status} + translate()
├── utils/
│   ├── __init__.py
│   ├── numbers.py                  # normalize_decimal — converte número BR → EN (ex: "1.234,56" → "1234.56")
│   ├── dates.py                    # DateFormat (Enum) + to_datetime — parse de data BR (curta e longa)
│   ├── text.py                     # strip_accents
│   ├── phone.py                    # normalize_phone — dígitos + código do país, sem inventar o 9º dígito
│   └── address.py                  # normalize_zip, split_city_state, state_from_zip (fallback por faixa de CEP)
├── shared/                         # models de domínio compartilhados ENTRE features (não confundir com features/orders/shared/, que é só entre subfeatures de orders)
│   ├── __init__.py                 # re-exporta Address, Customer, Customization, Delivery, Event, Financial, Order, PaymentItem, ProductItem, Receiver
│   ├── models.py                   # os dataclasses acima
│   └── schemas/
│       └── shared.schema.json      # $defs equivalentes em JSON Schema
├── features/
│   ├── __init__.py                 # re-exporta address_bp, auth_bp, orders_bp, sheet_bp (ponto de entrada do _server.py)
│   ├── address/                    # endereço por CEP, via ViaCEP; não depende da planilha conectada
│   │   ├── __init__.py             # re-exporta address_bp
│   │   ├── route.py                # address_bp — GET /address/<cep> (registrado direto no _server.py, sem before_request)
│   │   ├── service.py              # valida o CEP, monta o ZipAddress + AddressMapper
│   │   ├── repository.py           # chama o ViaCEP e traduz as falhas
│   │   ├── errors.py               # CP01 (422), CP02 (404), CP03 (502)
│   │   ├── models.py               # ZipAddress
│   │   └── response/
│   │       ├── schema.json
│   │       └── example.json
│   ├── auth/
│   │   ├── __init__.py             # re-exporta auth_bp
│   │   ├── route.py                # auth_bp — POST /auth + DELETE /auth (registrado direto no _server.py, sem before_request)
│   │   └── service.py              # AuthService — connect(credentials, sheet_id) + disconnect()
│   ├── sheet/
│   │   ├── __init__.py             # re-exporta sheet_bp
│   │   ├── route.py                # sheet_bp — PUT /sheet/<sheet_id> + DELETE /sheet (registrado direto no _server.py, sem before_request)
│   │   └── service.py              # SheetService — select(sheet_id) + remove()
│   └── orders/                     # a raiz é o próprio recurso Order; subfeatures são variações dele
│       ├── __init__.py             # só re-exporta orders_bp
│       ├── route.py                # orders_bp (pai) — GET /orders + GET /orders/<number>, before_request (check_connection), registra sub-blueprints
│       ├── service.py              # OrdersService (get_by_period, get_by_number) + OrdersMapper (to_response, to_item_response)
│       ├── repository.py           # OrdersRepository — get_by_period / get_by_number, mesmo cast numérico
│       ├── response/
│       │   ├── list/
│       │   │   ├── schema.json      # GET /orders — envelope {total, orders: [../item/schema.json]}
│       │   │   └── example.json
│       │   └── item/
│       │       ├── schema.json      # GET /orders/<pedido> — o Order sozinho; list/schema.json referencia este em orders[]
│       │       └── example.json
│       ├── shared/                 # só o que é específico de orders/ — os models cross-feature vivem em backend/shared/
│       │   ├── __init__.py         # re-exporta Order/Customer/etc de ....shared, e OrderMapper
│       │   └── mapper.py           # OrderMapper.to_model(row) — converte Series → Order
│       └── subfeatures/
│           ├── __init__.py         # re-exporta blueprints de cada subfeature
│           ├── deliveries/
│           │   ├── __init__.py
│           │   ├── models.py       # DeliveryTypeCount, DeliveriesSummary
│           │   ├── repository.py   # DeliveriesRepository — fetch por data, sem cast numérico
│           │   ├── service.py      # DeliveriesService + DeliveriesMapper
│           │   ├── route.py        # deliveries_bp — GET /orders/deliveries
│           │   └── response/
│           │       ├── schema.json
│           │       └── example.json
│           ├── payments/
│           │   ├── __init__.py
│           │   ├── repository.py   # PaymentsRepository — cast numérico de financeiro + produtos + parcelas
│           │   ├── service.py      # PaymentsService + PaymentsMapper
│           │   ├── route.py        # payments_bp — GET /orders/payments-pendent
│           │   └── response/
│           │       ├── schema.json
│           │       └── example.json
│           └── conversion/         # envio do pedido como conversão para a Meta (sem response/: sucesso é 204 sem corpo)
│               ├── route.py        # conversion_bp — PUT /orders/<number>/conversion
│               ├── service.py      # ConversionService.send — credencial → busca → já enviado? → validate → Meta → grava planilha
│               ├── repository.py   # ConversionRepository — get_by_number, mark(status, sent_at)
│               ├── validation.py   # validate(order) — levanta o erro CV* da primeira regra que barrar
│               ├── errors.py       # CV01–CV05 (422) + MT01–MT04 (credencial / Meta)
│               ├── models.py       # SheetStatus (Enviado/Negado/Teste/Ignorado)
│               └── meta/           # tudo que é específico da Meta
│                   ├── __init__.py
│                   ├── repository.py   # MetaRepository — ensure_configured (MT01), send_event (MT02/03/04), is_test_mode; lê a credencial do core/storage
│                   ├── normalizer.py   # build_user_data — hash SHA-256; normalização genérica vem de utils/
│                   ├── payload.py      # build_event, event_id_from_order_number, event_time_from_payment_date
│                   └── schemas/        # contrato do payload que sai para a Meta
│                       ├── event.schema.json
│                       └── example.json
```

---

## Rotas Definidas

| Método | Path | Blueprint | Descrição |
| --- | --- | --- | --- |
| `POST` | `/auth` | `auth_bp` | Recebe `credentials` (dict) + `sheet_id` e autentica o DataSource em memória |
| `DELETE` | `/auth` | `auth_bp` | Limpa credenciais e vm do DataSource em memória (mantém `sheet_id`) |
| `PUT` | `/sheet/{sheet_id}` | `sheet_bp` | Seleciona a planilha ativa no DataSource (mantém credenciais) |
| `DELETE` | `/sheet` | `sheet_bp` | Limpa a planilha ativa do DataSource (mantém credenciais) |
| `GET` | `/address/{cep}` | `address_bp` | Endereço de um CEP, com ou sem hífen. `422` (`CP01`) malformado, `404` (`CP02`) inexistente, `502` (`CP03`) ViaCEP indisponível |
| `GET` | `/orders/payments-pendent` | `payments_bp` | Pedidos com pagamento pendente (`amount_pendent > 0`) para uma data |
| `GET` | `/orders/deliveries` | `deliveries_bp` | Contagem de pedidos agrupada por tipo de entrega para uma data |
| `GET` | `/orders` | `orders_bp` | Lista completa de pedidos de um período (`?start=DD/MM/YY&end=DD/MM/YY`) |
| `GET` | `/orders/<pedido>` | `orders_bp` | Um pedido — exatamente o mesmo `Order` de `/orders`. `404` se não existir |
| `PUT` | `/orders/<pedido>/conversion` | `conversion_bp` | Envia o pedido para a Meta como conversão e grava o resultado na planilha. `204` sem corpo; falhas no contrato de erro (`404`, `422`, `401`, `502`, `503`) |

---

## Padrões Estabelecidos

### Blueprint re-export chain com blueprint pai

`orders/route.py` cria o blueprint pai `orders_bp`, que tem as rotas do próprio recurso e agrega os sub-blueprints.
`orders/__init__.py` só re-exporta. O `_server.py` registra só o pai:

```python
# orders/route.py
orders_bp = Blueprint("orders", __name__)
orders_bp.register_blueprint(deliveries_bp)
orders_bp.register_blueprint(payments_bp)

@orders_bp.before_request
def check_connection():
    if not data_source.is_ready():
        raise DataSourceNotReadyError()

@orders_bp.get("/orders")
def get_orders(): ...

@orders_bp.get("/orders/<number>")
def get_order(number: str): ...
```

Direção de import: `orders/route.py` importa as subfeatures; as subfeatures só importam
`orders/shared/`, nunca a raiz — é o que evita import circular.

```python
# _server.py
from .features import orders_bp
_app.register_blueprint(orders_bp)
```

Ao adicionar uma nova subfeature de orders, basta registrá-la em `subfeatures/__init__.py` — ela herda automaticamente o
`before_request` do pai. Rotas que não leem a planilha (`auth`, `sheet`, `address`) são registradas diretamente em
`_server.py` e **não** herdam o `check_connection`.

`GET /orders/<number>` (dinâmica) convive sem conflito com `GET /orders/payments-pendent` e `GET
/orders/deliveries` (estáticas) — o Werkzeug sempre prioriza rota estática sobre dinâmica no mesmo
nível, então a ordem de registro dos blueprints não importa aqui.

### Repository por subfeature

Cada subfeature tem seu próprio repository. O repository é o único lugar que:

- Chama o data source
- Converte `list[dict]` → `DataFrame`
- Faz cast numérico das colunas **do seu domínio**

`PaymentsRepository` converte financeiro, produtos e parcelas. `DeliveriesRepository` retorna o DataFrame bruto (sem
cast, pois não precisa de números).

### OrderMapper

`shared/mapper.py` centraliza a conversão de uma linha do DataFrame em um `Order` completo. Evita duplicação entre
subfeatures que precisam do model completo:

```python
# Em qualquer service de orders:
return [OrderMapper.to_model(row) for _, row in df.iterrows()]
```

### Slots de produto e pagamento

Constantes `PAYMENT_SLOTS = 6` e `PRODUCT_SLOTS = 7` em `sheet_mapper.py`, exportadas pelo `data_source/__init__.py`.
Qualquer `range` que itere slots usa essas constantes — fonte única de verdade.

### normalize_decimal

`utils/numbers.py` centraliza a conversão de formato numérico BR → EN. Usada nos repositories para cast de colunas
monetárias:

```python
df[col].astype(str).apply(normalize_decimal)  # "1.234,56" → "1234.56"
```

### CEP, cidade/UF e telefone — genérico, não é da Meta

`utils/address.py`, `utils/phone.py` e `utils/text.py` são normalização de dado brasileiro, sem
hash e sem saber que a Meta existe — servem a qualquer feature que precise do mesmo dado. O que é
regra de uma feature específica fica na feature.

```python
from maria_cacau.backend.utils import normalize_phone, split_city_state, state_from_zip

phone = normalize_phone("(11) 96325-5604")        # "5511963255604"
city, state = split_city_state("Rio de Janeiro - RJ")  # ("riodejaneiro", "rj")
state = state_from_zip(zip_code) or state          # UF pelo CEP; a da cidade só sem CEP válido
```

O que fica em `meta/normalizer.py`: só o hash (SHA-256) e a montagem do `user_data` com os nomes
de campo que a Meta espera (`em`, `ph`, `fn`...) — a parte que de fato é específica da Meta.

> **UF pelo CEP.** A UF enviada à Meta sai da faixa do CEP; a UF escrita na coluna Cidade só
> entra quando não há CEP válido — na planilha ela tem erros de digitação. O DF tem duas faixas,
> `70000–72799` e `73000–73699`, separadas por um trecho de Goiás (`72800–72999`).

### Envio de conversão — `PUT /orders/<pedido>/conversion`

O front manda só o número do pedido, sem corpo; o backend revalida, envia e grava.

**Contrato: o status HTTP diz o resultado.** Padrão de mercado para ação: sucesso sem corpo, falha
no contrato de erro que o backend já tem (`code`, `user_message`, `dev_message`). O front mostra
sucesso no `204` e não precisa buscar nada de novo.

| Situação | Status | Código |
| --- | --- | --- |
| Enviado (ou já estava `Enviado`) | `204` | — |
| Credencial da Meta não configurada | `503` | `MT01` |
| Pedido não existe | `404` | `DS22` |
| `Meta Status` = `Ignorado` | `422` | `CV01` |
| Sem telefone **e** sem e-mail | `422` | `CV02` |
| Sem `Data 1ªPgto` válida | `422` | `CV03` |
| Mais de 7 dias desde o pagamento | `422` | `CV04` |
| `TOTAL` ≤ 0 | `422` | `CV05` |
| Token inválido/expirado ou sem permissão (códigos 190, 102, 10, 200–299) | `401` | `MT03` |
| Meta fora do ar, timeout, 5xx, 429 ou limite de requisição (códigos 4, 17, 32, 613) — **não grava nada** | `502` | `MT02` |
| Meta recusou o evento — 4xx que não é limite nem autenticação (grava `Negado`) | `502` | `MT04` |
| Meta aceitou, mas a escrita na planilha falhou | `502` | `DS20` |

**Por que `PUT`, no singular e embaixo do pedido:** cada pedido tem no máximo uma conversão —
`PUT` num sub-recurso singular é "define a conversão deste pedido". O nome é `conversion`, não
`sell`: a venda já é o pedido; o que se cria é o registro dela como conversão na Meta, e é o termo
da própria API. **Idempotente:** repetir o `PUT` num pedido já `Enviado` devolve `204` sem falar
com a Meta (e a Meta também deduplica pelo `event_id`) — cobre o clique duplo ou a tela que
travou.

**Ordem no service:** credencial configurada → busca o pedido → já enviado? (sucesso) →
`validate()` → envia → **só depois da resposta** grava `Enviado` (ou `Teste`, com
`test_event_code`) + data. Recusa da Meta grava `Negado`; falha de rede e token inválido não
gravam nada. Avisos (`Negado` antes, dados incompletos) não bloqueiam e não voltam na resposta —
o front deduz dos dados do `GET /orders/<pedido>` se quiser mostrar.

**Comprovante no log**: quando a Meta aceita, o service registra
`META_CONVERSION_SENT  order=  events_received=  fbtrace_id=  test_mode=` **antes** de gravar na planilha —
se a escrita falhar (`DS20`), o comprovante não se perde. O `fbtrace_id` é o identificador que o suporte
da Meta usa para rastrear o evento. Na recusa (`MT04`) e no token inválido (`MT03`), o `fbtrace_id` vai
junto no `dev_message`, que a tela registra no log de erro. É a forma de provar, pelo próprio app, que um
envio chegou à Meta — o Gerenciador de Eventos posiciona o evento pela data do 1º pagamento, não pela
data do envio.

**Onde mora:** tudo em `orders/subfeatures/conversion/` (o path já está embaixo de `orders`, e herda
o `before_request` do pai), incluindo o client da Meta em `meta/`.

**Credencial da Meta: lida do storage do app, não recebida por rota**. O backend roda dentro do app, então aproveita
isso: o front grava a credencial ao
importar o JSON de credenciais (bloco `maria_cacau.meta`, ver abaixo) e o backend lê do mesmo
`core/storage` — sem mexer no `POST /auth`.

**Formato do JSON de credenciais:**
o mesmo arquivo da service account do Google
ganha um bloco opcional do app. `AuthRepository.configure` tira o bloco com `pop` **antes** de
autenticar e salvar — a credencial do Google guardada continua idêntica ao arquivo original.

```json
{
  "type": "service_account",
  "...": "demais campos do Google",
  "maria_cacau": {
    "meta": { "access_token": "...", "dataset_id": "...", "test_event_code": null }
  }
}
```

Sem o bloco, o import não mexe na credencial da Meta já salva. Bloco `meta`
sem `access_token` ou `dataset_id` → `AUTH002`, e nada é gravado. Remover as credenciais apaga
também as chaves da Meta. O `sheet_id` **não** entra no bloco — o cadastro de planilhas é uma lista própria, com várias
planilhas.

| Chave (`StorageKey`, em `core/storage/_keys.py`) | Storage | Conteúdo |
| --- | --- | --- |
| `META_ACCESS_TOKEN` (`meta-access-token`) | `SecurityStorage` | o token, texto puro |
| `META_SETTINGS` (`meta-settings`) | `CacheStorage` (`~/.mariacacau`) | `{"dataset_id": "...", "test_event_code": null}` |

As chaves ficam num enum compartilhado porque são contrato entre dois consumidores — quem grava
(front) e quem lê (backend). O `MetaRepository` lê **a cada envio**: trocar a credencial vale no
próximo clique.

**Dois repositories na subfeature**: `ConversionRepository`
(planilha, via `data_source`) e `MetaRepository` (Meta, via HTTP + storage). O service só orquestra
e não toca storage nem HTTP. Com `test_event_code` preenchido, o envio vai para a área de teste e grava `Teste`.

**`SheetStatus` (vocabulário `Enviado`/`Negado`/`Teste`/`Ignorado`) mora em `conversion/models.py`,
não no data source** — validar o **valor** de um campo é regra de quem escreve, não da fonte de
dados.

Todo erro `DS*` precisa de entrada em `_HTTP_STATUS` (`backend/errors/_mapper.py`); sem ela cai no
fallback `500`. `SheetColumnNotFoundError` e `SheetWriteError` → `502` (problema do lado da
planilha), `SheetFieldNotWritableError` → `500` (bug de código), `OrderNotFoundError` → `404`.

**Texto de erro para o usuário:** `user_message` segue o padrão dos erros `DS*` já existentes. A
regra de [`code/conventions.md`](../code/conventions.md) sobre strings de UI em
`assets/strings.py` continua valendo para qualquer rótulo de tela — não mandar rótulo de campo
pelo backend.

### `Customer`, `Financial` e `Order` — compartilhados entre features (`backend/shared/`)

Os models de domínio usados por mais de uma feature vivem em `backend/shared/models.py` (Python) e
`backend/shared/schemas/shared.schema.json` (JSON Schema); `orders/shared/` só os re-exporta.

Campos de `Financial` além de `total` (`subtotal`, `discount`, `shipping`, `amount_pendent`,
`pay_on_pickup`, `payments`) têm default `None`, não `0`/`[]`/`false`: um zero fingiria "sem
desconto", enquanto `null` diz "não calculado" sem ambiguidade. Em `Customer` só `name` é
obrigatório.

### Estrutura de contratos por subfeature

Cada subfeature tem uma pasta `response/` com:

- `schema.json` — contrato JSON Schema da response
- `example.json` — exemplo de payload real

Tipos compartilhados entre features (Address, Customer, Financial, Order etc.) ficam em
`backend/shared/schemas/shared.schema.json`. Tipos compartilhados só dentro de uma feature ficam
num `schemas/shared.schema.json` da própria feature.

### `GET /orders/<pedido>` e o objeto `Meta` — dado bruto, sem regra de negócio

Ler um pedido específico é responsabilidade de `orders/`, não de `conversion/`. **Contrato idêntico ao de
`GET /orders`** — o `Order` não muda;
a mudança se resume a um objeto novo na resposta (`meta`, em **todas** as rotas de `orders/`) e um
endpoint que sempre desce 1 order. `meta` (`Meta.status`/`Meta.sent_at`) é lido direto das
colunas `Meta Status`/`Meta Dt Envio`, sem nenhuma interpretação, e montado no `OrderMapper` —
não no service da rota — justamente para que as rotas não divirjam:

```python
# orders/shared/mapper.py
class OrderMapper:
    @staticmethod
    def _meta(row: Series) -> Meta:
        return Meta(
            status=str(row.get(SheetCols.META_STATUS, "")).strip() or None,
            sent_at=str(row.get(SheetCols.META_SENT, "")).strip() or None,
        )
```

O mesmo pedido desce com JSON idêntico em `/orders` e em `/orders/<pedido>`. Mapper como classe
com `@staticmethod` segue a exceção de [`code/conventions.md`](../code/conventions.md#utilitários-e-mappers).

Essa rota **não** devolve diagnóstico de pré-validação; o front filtra o dado cru conforme o uso. Quem decide se o
pedido pode ir para a Meta é só
`orders/subfeatures/conversion/validation.py`, que lê essas mesmas colunas no momento do envio — o
`GET` só expõe o dado cru, igual `orders/` já expõe qualquer outra coluna.

### Lista e pedido único juntos, na raiz de `orders/`

`GET /orders` e `GET /orders/<pedido>` são o mesmo
recurso (`Order`), com o mesmo contrato — só muda "lista" ou "um item". Padrão REST: mesmo
route/service/repository, duas rotas. Com o mesmo route/service/repository, o contrato idêntico é garantia da estrutura,
não disciplina.

```python
# orders/service.py
def get_by_period(self, start, end) -> list[Order]: ...

def get_by_number(self, number) -> Order:
    df = self._repo.get_by_number(number)   # DataFrame de 1 linha, mesmo cast numérico da lista
    if df.empty:
        raise OrderNotFoundError(number)
    return OrderMapper.to_model(df.iloc[0])
```

Critério para o que continua separado: `payments/` e `deliveries/` são outros casos de uso —
`payments` é filtro com regra de negócio (`amount_pendent > 0`), `deliveries` devolve outro
contrato (contagem agrupada). Mesmo recurso e mesmo contrato ficam juntos; regra ou formato
diferente vira subfeature própria.

**Onde mora:** o recurso principal fica na raiz do
pacote `orders/` (`route.py`, `service.py`, `repository.py`, `response/`), e `subfeatures/` guarda só
as variações. Em Python, o próprio pacote já é o "source" — uma pasta extra (`source/` ou uma
subfeature chamada `orders/` dentro de `orders/`) seria redundante. As rotas do recurso usam o próprio `orders_bp`.

O pedido único passa pelo mesmo `_to_dataframe` da lista, com o mesmo cast numérico.

`GET /orders/<pedido>` inexistente devolve `404` via `OrderNotFoundError` (`DS22`).

---

## GoogleSheetsDataSource

Vive em `data_source/_google_sheets.py`. Singleton exposto como `data_source: Final` no `__init__.py` do pacote.

**Métodos públicos (DataSourceProtocol):**

| Método | Descrição |
| --- | --- |
| `is_ready() -> bool` | True quando `_vm` está instanciado (credenciais + sheet setados) |
| `set_credentials(credentials)` | Autentica com dict da service account; cria `_vm` se a planilha já estiver definida |
| `clear_credentials()` | Limpa `_client` e `_vm` da memória; mantém `_sheet_id` |
| `clear_sheet()` | Limpa a planilha ativa da memória; mantém as credenciais |
| `set_sheet(sheet_id)` | Guarda sheet em memória e dispara prewarm; cria `_vm` se o client já estiver definido |
| `fetch_orders_by_date(date)` | Delega para `_vm.fetch({date})` + aplica `SheetNormalizer.normalize()` |
| `fetch_orders_by_period(start, end)` | Delega para `_vm.fetch(date_range)` + aplica `SheetNormalizer.normalize()` |
| `fetch_order_by_number(number)` | Busca exata por chave (número do pedido). Devolve `dict \| None`; `None` se não encontrado |
| `update_order(number, fields)` | Atualiza campos de um pedido existente. Valida `fields` contra `WRITABLE_COLS` antes de tocar na planilha |

---

## Escrita — `update_order`

O contrato é **agnóstico de qual
feature está escrevendo** — o data source não sabe que a Meta existe, nem sabe o que é um
cadastro de pedido. Ele só sabe: registros têm uma chave, campos têm um nome lógico, e um
conjunto fixo de campos pode ser alterado.

```python
def fetch_order_by_number(self, number: str) -> dict | None: ...

def update_order(self, number: str, fields: dict[str, str]) -> None:
    """Atualiza campos de um pedido existente, identificado pelo número. Só aceita chaves de
    WRITABLE_COLS — nunca altera a coluna PEDIDO, nunca cria linha nova."""
```

**Por que não `write(row, col, value)`.** Linha e coluna são
vocabulário de planilha. O dia em que o Sheets for trocado por um banco, não existe "linha 221,
coluna DC" — todo chamador teria que ser reescrito. Falar em chave de domínio + nome de coluna é o
que torna a troca de fonte transparente para quem consome o data source.

**A linha nunca é guardada entre a busca e a escrita.** `update_order` resolve a posição da linha
pela chave *no momento de escrever*, não recebe um índice de uma chamada anterior a
`fetch_order_by_number`. Protege contra a linha ter mudado de posição entre a busca e o clique
(reordenação, inserção de linha) — e, como efeito colateral, uma linha órfã sem a chave preenchida
não pode ser alvo de escrita.

**`WRITABLE_COLS`, em `sheet_mapper.py`, é a única proteção contra escrita ampla.** A planilha é
operada por pessoas o dia inteiro; um `update` genérico seria risco desproporcional. Cada feature
que passa a escrever um campo novo adiciona a coluna à lista — hoje `META_STATUS` e
`META_SENT`. `update_order` recusa o lote inteiro se qualquer campo estiver fora da lista, antes
de fazer qualquer chamada à API.

**Validação do valor (não da coluna) fica fora do data source.** O vocabulário aceito num campo —
por exemplo, que `Meta Status` só aceita `Enviado`/`Negado`/`Teste`/`Ignorado` — é regra de
domínio de quem escreve, não da fonte de dados. Essa validação mora na feature que a possui
(`backend/features/orders/subfeatures/conversion/`, para o caso da Meta), não em `data_source/`.

**Nomes alternativos de coluna.** `COLUMN_ALIASES` (`sheet_mapper.py`) mapeia nomes alternativos
para o canônico — hoje `"data postagem" → data`. É usado em dois lugares, para achar a coluna e
para nomear a chave do dict: `_SheetsViewModel._find_col` e `SheetNormalizer._RENAMES`. Os títulos
são comparados já normalizados (`_utils.normalize_header`: minúsculas, espaços e quebras de linha
colapsados). Sem a coluna de data, o `fetch` levanta `SheetColumnNotFoundError` (`DS19`, `502`) —
nunca lê a planilha inteira como fallback.

**Escrita confere coluna e linha numa só leitura**. O cabeçalho e as linhas
ficam em cache e a planilha é editada à mão. Antes do `batch_update`, `_locate_for_write` faz **um**
`batch_get` com o título das colunas de destino, o título da coluna `PEDIDO` e a célula `PEDIDO` da linha
conhecida. Título que não bate (coluna inserida ou movida com o app aberto) recarrega o cabeçalho e
descarta as linhas conhecidas; linha que não bate é localizada de novo. Sem a conferência da coluna, o
envio gravaria `Enviado` e a data sobre outra coluna. O `_load_schema` preenche os índices antes de marcar
o cabeçalho como carregado — o prewarm roda fora do lock.

**Custo de cota — cache da aba e das linhas**. A cota do Sheets conta
**chamadas**, não volume — então o que importa é quantas requisições cada ação faz:

| Onde | Como | Por quê |
| --- | --- | --- |
| `_SheetsViewModel.database` | A aba (`gspread.Worksheet`) é aberta uma vez e reaproveitada | Abrir custa 2 leituras de metadado (planilha + aba) e o objeto não mantém conexão, só o endereço. O `gspread` monta os ranges pelo **título** da aba, então qualquer `APIError` (ex.: aba renomeada) descarta o cache via `on_api_error()` no `handle_api` |
| `_SheetsViewModel._rows` | Número de pedido normalizado → linha, preenchido ao achar a linha pela coluna `PEDIDO` | Evita reler a coluna inteira |
| `fetch_by_order_number` | Com linha conhecida, lê só ela e confere a coluna `PEDIDO`; se não bate, volta para a busca pela coluna | Dado sempre atual (nada do pedido fica em cache, só a linha) e pega planilha reordenada |
| `update_order` | Com linha conhecida, confere a **célula** `PEDIDO` dela (1 leitura) antes do `batch_update`; se não bate, localiza de novo | Entre a releitura e a escrita há a chamada à Meta — gravar na linha errada marcaria outro pedido |

O log `DATA_SOURCE_API` (`reads=`/`writes=` por request) conta as chamadas, envolvendo o
`http_client.request` do `gspread` em `_usage.py` e registrando no `after_request` do `_server.py`:

| Ação | Chamadas à API |
| --- | --- |
| `GET /orders/<pedido>` | 2 leituras (1 se o pedido já foi buscado) |
| `PUT /orders/<pedido>/conversion` | 2 leituras + 1 escrita |

Não há retry automático em `429`.

**Erros de escrita** (`errors/_errors.py`):

| Código | Erro | Quando |
| --- | --- | --- |
| `DS19` | `SheetColumnNotFoundError` | O nome de uma coluna esperada (chave ou campo) não existe no header |
| `DS20` | `SheetWriteError` | A chamada de escrita à API falhou por um motivo não coberto pelos erros de rede/quota |
| `DS21` | `SheetFieldNotWritableError` | Algum campo de `fields` não está em `WRITABLE_COLS` |
| `DS22` | `OrderNotFoundError` | O número do pedido não foi encontrado na hora de escrever |

---

## Operação — Google Sheets

**Autenticação:** Service Account do Google Cloud (projeto "Projeto Contagem"). O `.json` da
service account nunca vai no repositório (`.gitignore`). Configurado pela UI em
**Segurança → Configurar certificado**. Credenciais salvas via `SecurityStorage` — o cofre do
sistema operacional quando o dado cabe, arquivo protegido quando não cabe (ver
[`app-infrastructure.md`](../architecture/clean-architecture/app-infrastructure.md#camada-de-storage-corestorage)).

**Escopo de autenticação:** `spreadsheets` (leitura e escrita), em
`_google_sheets.py`. O escopo é pedido na hora de autenticar (`Credentials.from_service_account_info`), não
vive na credencial em si: a mesma service account, com escopo diferente, autentica com permissões
diferentes.

**Conectar planilha:** **Arquivo → Conectar nova planilha** → popup pede link/ID → salva em
`~/.mariacacau/sheets.json` (via `CacheStorage`) → aparece em **Arquivo → Planilhas conectadas**.

**Convenção de datas:** formato no Sheets é `DD/MM/YY` ou `DD/MM/YYYY`. Ordenação sempre via
`to_datetime` (nunca sort lexicográfico).

---

## Decisões Arquiteturais

- **Dependências:** o que o backend pode importar de fora está na tabela de
  [regras de dependência](../architecture/clean-architecture/overview.md#regras-de-dependência-entre-módulos)
- **Local, sem serviço online:** [`0011`](../decisions/0011-backend-local.md)
- **Feature-based, não layer-based:** organização por domínio (`features/orders/subfeatures/`) em vez de por
  responsabilidade técnica (`services/`, `repositories/`). Cada feature tem tudo que precisa dentro da sua pasta
- **`subfeatures/` dentro de `orders/`:** `deliveries` e `payments` são projeções do mesmo domínio de pedidos —
  agrupados sob `orders/` com nível `subfeatures/` para deixar `orders/` livre para `shared/` e `schemas/`
- **`shared/` em vez de `models/`:** nome comunica que os arquivos são compartilhados entre subfeatures. `models.py` +
  `mapper.py` em vez de `order.py` + `order_mapper.py` — contexto vem da pasta pai
- **`backend/shared/` para o que é compartilhado entre features:** mesmo nome, um nível acima, pro mesmo motivo — não é
  acaso ter dois `shared/`, é o mesmo critério aplicado em duas escalas (dentro de uma feature, entre features).
  `Customer`/`Financial`/`Order`/etc. vivem em `backend/shared/models.py`, e `orders/shared/__init__.py` só re-exporta
  de lá
- **`set_credentials(raw_json)`:** recebe o JSON bruto, não o path do arquivo
- **Roteamento Flask (Abordagem A):** `test_client()` in-process — ver [`routes-decision.md`](routes-decision.md)
- **Retorno neutro, leitura e escrita:** `list[dict]` na busca por período, `dict | None` na busca por chave — agnóstico
  de fonte de dados nos dois sentidos. `update_order(number, fields)` fala em chave de domínio e nome de coluna, nunca
  em linha/coluna de planilha — ver ["Escrita — `update_order`"](#escrita--update_order)
- **Contrato de erros em duas camadas:** `DataSourceError` carrega `code`, `user_message`, `dev_message` (agnóstico de
  transporte). `BackendError` em `backend/errors/` adiciona `http_status`. `_mapper.py` faz a tradução via tabela
  `{DataSourceError type → http_status}`. `@app.errorhandler(DataSourceError)` no `_server.py` captura tudo
  automaticamente.
- **Códigos de erro `DS01–DS22`:** prefixo `DS` para DataSource, numerados na ordem de declaração em `_errors.py`.
- **Validação de coluna no data source, validação de valor na feature:** `WRITABLE_COLS` (quais campos podem ser
  escritos) é preocupação do data source, porque protege a planilha compartilhada de qualquer feature. O vocabulário
  aceito dentro de um campo (ex: os quatro valores de `Meta Status`) é regra de negócio de quem escreve, e mora na
  feature dona daquele domínio — nunca em `data_source/`.
- **A janela de 7 dias, os textos de status da Meta e o fuso (`America/Sao_Paulo`) existem nos dois lados:** o app
  (`meta_conversion/domain/`) os usa para mostrar o aviso antes do envio, o backend (`conversion/validation.py`,
  `utils/dates.py`) para recusar. A separação app/backend impede importar de um lado para o outro; por isso, mudar
  uma dessas regras exige mudar as duas

---

## Referências

- [`routes-decision.md`](routes-decision.md) — comparação Flask vs funções diretas (decisão: Flask)
- [`local-integration.md`](local-integration.md) — `LocalClient` e `BackendServer`
- [`networking/overview.md`](../architecture/networking/overview.md) — módulo network
- [`0011`](../decisions/0011-backend-local.md) — o backend roda local
- `maria_cacau/backend/shared/models.py` — dataclasses do domínio, compartilhados entre features
- `maria_cacau/backend/features/orders/shared/mapper.py` — OrderMapper
- `maria_cacau/backend/data_source/sheet_mapper.py` — mapeamento de colunas/tabs + slots
- `maria_cacau/backend/shared/schemas/shared.schema.json` — JSON Schema compartilhado entre features
