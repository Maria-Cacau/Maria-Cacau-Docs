# Routes Design — Abordagens Comparadas

> Abordagens para o roteamento do backend local. Decisão: **Abordagem A** (Flask com `test_client()`).
> A Abordagem B foi descartada.

---

## Abordagem A — Flask com `test_client()` — escolhida

Usa o Flask real, mas sem `app.run()`. O roteamento é feito pelo próprio Flask via `test_client()`, que processa
requests in-process (sem rede).

### Route file

```python
# backend/routes/orders.py
from flask import Blueprint, request, jsonify
from ..services.orders_service import OrdersService

orders_bp = Blueprint("orders", __name__, url_prefix="/orders")
_service = OrdersService()


@orders_bp.get("/deliveries")
def get_deliveries():
    date = request.args.get("date")
    data = _service.get_deliveries(date)
    return jsonify(data), 200


@orders_bp.get("/payments-pendent")
def get_payments_pendent():
    date = request.args.get("date")
    data = _service.get_payments_pendent(date)
    return jsonify(data), 200
```

### Server

```python
# backend/_server.py
from flask import Flask
from .routes.orders import orders_bp
from ..core.network._request import HTTPRequest
from ..core.network._response import HTTPResponse

_app = Flask(__name__)
_app.register_blueprint(orders_bp)
_client = _app.test_client()


class BackendServer:
    def execute(self, request: HTTPRequest) -> HTTPResponse:
        response = _client.open(
            request.path,
            method=request.method,
            query_string=request.params,
            json=request.body,
        )
        return HTTPResponse(
            status_code=response.status_code,
            headers=dict(response.headers),
            body=response.data,
        )
```

### O que entra com Flask

| Item | Origem |
| --- | --- |
| `Blueprint` | Flask — agrupa rotas por domínio |
| `request.args` | Flask — proxy thread-local do contexto de request |
| `jsonify()` | Flask — serializa dict para `application/json` |
| `test_client()` | Flask — processa requests sem servidor HTTP |
| Contexto de aplicação | Flask — gerenciado internamente pelo `test_client()` |

### O que sai com Flask

Dependência do Flask no projeto. Camada de conversão obrigatória: `flask.Response` → seu `HTTPResponse`. O
`BackendServer` precisa do `test_client()` como intermediário — você não chama as funções de rota diretamente.

---

## Abordagem B — Funções diretas + `match/case` (descartada)

Sem dependência externa. As funções de rota recebem params explicitamente e retornam `HTTPResponse` diretamente. O
`BackendServer` roteia com `match/case`.

### Route file

```python
# backend/routes/orders.py
import json
from ..services.orders_service import OrdersService
from ...core.network._response import HTTPResponse

_service = OrdersService()


def get_deliveries(date: str) -> HTTPResponse:
    data = _service.get_deliveries(date)
    return HTTPResponse(200, {}, json.dumps(data).encode())


def get_payments_pendent(date: str) -> HTTPResponse:
    data = _service.get_payments_pendent(date)
    return HTTPResponse(200, {}, json.dumps(data).encode())
```

### Server

```python
# backend/_server.py
from ..core.network._request import HTTPRequest
from ..core.network._response import HTTPResponse
from .routes import orders


class BackendServer:
    def execute(self, request: HTTPRequest) -> HTTPResponse:
        match (request.method, request.path):
            case ("GET", "/orders/deliveries"):
                return orders.get_deliveries(request.params.get("date"))
            case ("GET", "/orders/payments-pendent"):
                return orders.get_payments_pendent(request.params.get("date"))
            case _:
                return HTTPResponse(404, {}, b'{"error": "not_found"}')
```

### Vantagens

- Zero dependência — Python puro
- Funções de rota são funções normais, testáveis diretamente
- `match/case` já é o router — sem Registry, sem decorator, sem contexto
- `HTTPRequest`/`HTTPResponse` fluem sem conversão
