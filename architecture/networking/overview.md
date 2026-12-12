# Camada de Network — Python

> Documenta o módulo `core/network/` real, exceto onde marcado como backlog/futuro.
> Origem do design (comparação com GSNetworking, estudo do Swift): [`pocs/architecture/gsnetworking-study.md`](https://github.com/Maria-Cacau/Maria-Cacau-Study/blob/main/pocs/architecture/gsnetworking-study.md).
> Integração com o backend local (`LocalClient`, contrato do backend): [`backend/local-integration.md`](../../backend/local-integration.md).
> Pontos de extensão futuros e setup pendente: [`network-backlog.md`](network-backlog.md).
> Convenção de underscores em arquivo interno de módulo (`_arquivo.py`): [`../clean-architecture/overview.md`](../clean-architecture/overview.md).

---

## Princípio central

A lib cuida **só do transporte**. Quem consome decide:
- O modelo de resposta (dataclass, Pydantic, dict — não importa para a lib)
- A semântica de negócio
- O mapeamento para erros de domínio

---

## Estrutura de arquivos

```
maria_cacau/
└── core/
    └── network/
        ├── __init__.py       ← exports públicos do módulo
        ├── _method.py        ← enum HTTPMethod            (nível baixo)
        ├── _request.py       ← dataclass HTTPRequest      (nível baixo)
        ├── _response.py      ← dataclass HTTPResponse     (nível baixo)
        ├── _errors.py        ← exceções tipadas           (nível baixo)
        ├── _client.py        ← contrato + LocalClient + HTTPClient  (nível baixo)
        ├── _config.py        ← client ativo + override
        └── api.py            ← class API (ABC)                   (nível alto)
```

Convenção de underscore em arquivo interno (`_client.py`, `_config.py`, etc.) explicada em [`../clean-architecture/overview.md`](../clean-architecture/overview.md). `api.py` não tem underscore porque é a interface pública principal.

---

## Nível baixo

### `_method.py` — HTTPMethod

```python
from enum import StrEnum

class HTTPMethod(StrEnum):
    GET    = "GET"
    POST   = "POST"
    PUT    = "PUT"
    DELETE = "DELETE"
```

`StrEnum` (Python 3.11+) faz com que `HTTPMethod.GET == "GET"` seja verdadeiro — não precisa de `.value` em lugar nenhum. Direto no `httpx.request(method=request.method, ...)`.

---

### `_request.py` — HTTPRequest

```python
from dataclasses import dataclass, field
from ._method import HTTPMethod

@dataclass
class HTTPRequest:
    path:    str                               # só o /caminho, sem base_url
    method:  HTTPMethod            = HTTPMethod.GET
    headers: dict[str, str]        = field(default_factory=dict)
    params:  dict[str, str] | None = None     # query params: ?a=1&b=2
    body:    dict | None           = None     # payload JSON (POST/PUT)
```

Só carrega dados. Nenhuma lógica aqui — DTO puro. `path` é obrigatório, `method` default `GET` — é o que permite `API.__init__` criar `self.parameters = HTTPRequest(path=self.path)` sem especificar método.

---

### `_response.py` — HTTPResponse

```python
import json
from dataclasses import dataclass

@dataclass
class HTTPResponse:
    status_code: int
    headers:     dict[str, str]
    body:        bytes

    def json(self) -> dict:
        return json.loads(self.body)

    @property
    def is_success(self) -> bool:
        return 200 <= self.status_code < 300
```

O `json()` fica aqui por conveniência, mas o decode para um tipo específico é responsabilidade do consumer (via `API.entity()`).

---

### `_errors.py` — Exceções tipadas

```python
from ._response import HTTPResponse

class NetworkError(Exception):
    """Erro base da camada de network."""

class NetworkNotConfiguredError(NetworkError):
    """configure() não foi chamado antes de usar a lib. Mensagem fixa, sem argumentos."""
    def __init__(self):
        super().__init__("Network não configurada. Chame configure() antes de fazer requests.")

class HTTPRequestError(NetworkError):
    """Erro antes de receber resposta (conectividade, timeout, URL inválida)."""
    def __init__(self, message: str, cause: Exception | None = None):
        super().__init__(message)
        self.cause = cause

class HTTPResponseError(NetworkError):
    """Resposta recebida com status de erro (4xx, 5xx)."""
    def __init__(self, status_code: int, response: HTTPResponse):
        super().__init__(f"HTTP {status_code}")
        self.status_code = status_code
        self.response = response
```

Hierarquia simples: `NetworkError` é o pai de tudo. Consumer pode capturar genérico ou específico.

---

### `_config.py` — Client ativo + override

Guarda qual client está em uso — não mais uma string de URL. A escolha do client (local ou HTTP real) fica aqui, centralizada.

```python
from ._client import HTTPClientContract
from ._errors import NetworkNotConfiguredError

_active_client: HTTPClientContract | None = None
_override_client: HTTPClientContract | None = None

def configure(client: HTTPClientContract) -> None:
    """Configura o client ativo. Chamar uma vez no __main__.py."""
    global _active_client
    _active_client = client

def override(client: HTTPClientContract) -> None:
    """Substitui o client — útil para testes ou WireMock."""
    global _override_client
    _override_client = client

def clear_override() -> None:
    """Remove o override. Volta ao client padrão."""
    global _override_client
    _override_client = None

def get_client() -> HTTPClientContract:
    """Retorna o client ativo (override se existir, padrão caso contrário)."""
    client = _override_client or _active_client
    if client is None:
        raise NetworkNotConfiguredError()
    return client
```

**Cenários suportados:**

| Cenário | Como usar |
|---------|-----------|
| Backend local (agora) | `configure(LocalClient(backend=BackendServer()))` no `AppCoordinator` — ver [`backend/local-integration.md`](../../backend/local-integration.md) |
| API HTTP real (futuro, `HTTPClient` ainda não existe) | `configure(HTTPClient(base_url="https://api.mariacacau.com.br"))` |
| Testes / mock | `override(FakeClient())` — qualquer objeto com `execute()`, ver "Como o consumer usa" abaixo |

---

### `_client.py` — Contrato + implementação HTTP real

```python
import httpx
from typing import Protocol
from ._request import HTTPRequest
from ._response import HTTPResponse
from ._errors import HTTPRequestError, HTTPResponseError


# ── Contrato ──────────────────────────────────────────────────────────

class HTTPClientContract(Protocol):
    """
    Contrato que qualquer client precisa cumprir.
    Protocol = duck typing explícito: não precisa herdar, só implementar execute().
    """
    def execute(self, request: HTTPRequest) -> HTTPResponse: ...


# ── Implementação HTTP real (futuro) ──────────────────────────────────

class HTTPClient:
    """
    Faz requests reais via httpx.
    Usar quando houver um servidor HTTP externo.
    """
    def __init__(
        self,
        base_url: str,
        default_headers: dict[str, str] | None = None,
        middlewares: list = [],   # vazio agora — ponto de extensão futuro
    ):
        self._base_url = base_url.rstrip("/")
        self._default_headers = default_headers or {}
        self._middlewares = middlewares

    def execute(self, request: HTTPRequest) -> HTTPResponse:
        url = f"{self._base_url}/{request.path.lstrip('/')}"
        headers = {**self._default_headers, **request.headers}

        try:
            response = httpx.request(
                method=request.method,
                url=url,
                headers=headers,
                params=request.params,
                json=request.body,
            )
        except httpx.RequestError as exc:
            raise HTTPRequestError(str(exc), cause=exc) from exc

        http_response = HTTPResponse(
            status_code=response.status_code,
            headers=dict(response.headers),
            body=response.content,
        )

        if not http_response.is_success:
            raise HTTPResponseError(response.status_code, http_response)

        return http_response
```

> A segunda implementação de `HTTPClientContract` é o `LocalClient`, que roteia pro backend in-process em vez de fazer request real — ver [`backend/local-integration.md`](../../backend/local-integration.md).

---

## Nível alto

### `api.py` — API (ABC)

> Corrigido em 23/08/2026 contra o código real (`maria_cacau/core/network/api.py`) — a proposta
> original tinha `method`/`headers`/`params`/`body`/`base_url` como properties sobrescrevíveis
> mais um `_to_request()` que montava o `HTTPRequest` a partir delas. A implementação real
> simplificou para um único `HTTPRequest` mutável (`self.parameters`) que a subclasse configura
> direto no `__init__` — sem override de `base_url` por endpoint (não existe ainda; se precisar,
> ver [`network-backlog.md`](network-backlog.md)).

Quem consome herda dessa classe.

```python
from abc import ABC, abstractmethod
from typing import Type, TypeVar, final

from ._config import get_client
from ._errors import HTTPResponseError
from ._request import HTTPRequest
from ._response import HTTPResponse

EntityT = TypeVar("EntityT")


class API(ABC):
    def __init__(self) -> None:
        super().__init__()
        self.parameters = HTTPRequest(path=self.path)

    @property
    @abstractmethod
    def path(self) -> str: ...

    @final
    def call(self) -> HTTPResponse:
        """Executa a request. Levanta HTTPResponseError se a resposta não for 2xx."""
        response = get_client().execute(self.parameters)
        if not response.is_success:
            raise HTTPResponseError(response.status_code, response)
        return response

    @final
    def entity(self, cls: Type[EntityT]) -> EntityT:
        """O tipo precisa aceitar **kwargs (dataclass ou similar)."""
        return cls(**self.call().json())
```

A subclasse configura `self.parameters` (um `HTTPRequest`) no seu próprio `__init__` — método, headers, params, body são atributos mutáveis do `HTTPRequest`, não properties da `API`.

---

### `__init__.py` — O que é público

```python
from ._client import HTTPClientContract, LocalClient
from ._config import clear_override, configure, override
from ._errors import HTTPRequestError, HTTPResponseError, NetworkError
from ._method import HTTPMethod
from ._request import HTTPRequest
from ._response import HTTPResponse
from .api import API
```

Consumer importa assim:
```python
from maria_cacau.core.network import API, HTTPMethod, configure, LocalClient
```

Nada de `_client`, `_config` diretamente além do que é reexportado — são detalhes de implementação.

---

## Como o consumer usa

### Definir um endpoint

```python
from maria_cacau.core.network import API, HTTPMethod

class GetPedidosPendentesAPI(API):
    @property
    def path(self) -> str:
        return "/pedidos/pendentes"

class CriarPedidoAPI(API):
    def __init__(self, dados: dict):
        super().__init__()
        self.parameters.method = HTTPMethod.POST
        self.parameters.body = dados

    @property
    def path(self) -> str:
        return "/pedidos"
```

### Chamar (em repositório ou use case)

```python
from dataclasses import dataclass

@dataclass
class Pedido:
    id: str
    status: str
    total: float

# Retorna lista (ajustar entity() para suportar listas é uma evolução futura)
response = GetPedidosPendentesAPI().call()
data = response.json()  # consumer decide o que fazer com o dict

# Ou para um objeto único:
pedido = GetPedidoDetalheAPI(id="123").entity(Pedido)
```

### Para testes / mock

`HTTPClient` (implementação HTTP real via httpx) ainda não existe — ver [`network-backlog.md`](network-backlog.md). Por
ora, override funciona com qualquer objeto que cumpra `HTTPClientContract` (`execute(request) -> HTTPResponse`),
incluindo um mock simples ou um double escrito à mão:

```python
from maria_cacau.core.network import override, clear_override, HTTPResponse

class FakeClient:
    def execute(self, request):
        return HTTPResponse(status_code=200, headers={}, body=b'{"ok": true}')

override(FakeClient())
# ... testes
clear_override()
```

Em testes com pytest, o padrão mais seguro — garante limpeza mesmo se o teste falhar:

```python
# conftest.py
import pytest
from maria_cacau.core.network import override, clear_override

@pytest.fixture(autouse=True)
def use_fake_client():
    override(FakeClient())
    yield
    clear_override()
```

---

## Backlog e setup pendente

Pontos de extensão futuros (retry, auth, logging, async, etc.) e o passo de adicionar `httpx`
ao `pyproject.toml` ficaram em [`network-backlog.md`](network-backlog.md).
