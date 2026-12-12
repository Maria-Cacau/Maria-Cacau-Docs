# Integração Backend + Network + Local Client

> Como o backend local (in-process, sem servidor real) se conecta à camada de network.
> Para o módulo de network em si, ver [`architecture/networking/overview.md`](../architecture/networking/overview.md).
> Para o backend (rotas, estrutura), ver [`backend/overview.md`](overview.md).
> Para a decisão de usar `execute()` em vez de `handle()`, ver [`backend/routes-decision.md`](routes-decision.md).

---

## `LocalClient` — implementação local do `HTTPClientContract`

Roteia requests para o backend local (in-process). Nenhuma rede envolvida — Python chamando Python diretamente.
Cada chamada passa por `observability.track()`, que loga `path`, `method`, `status` e `duration_s`.

```python
# core/network/_client.py

class LocalClient:
    """
    Roteia requests para o backend local (in-process).
    Nenhuma rede envolvida — Python chamando Python diretamente.
    """
    def __init__(self, backend: HTTPClientContract):
        self._backend = backend

    def execute(self, request: HTTPRequest) -> HTTPResponse:
        return observability.track(request, lambda: self._backend.execute(request))
```

`LocalClient` recebe qualquer objeto que cumpra `HTTPClientContract` (`execute(request) -> HTTPResponse`)
— o mesmo contrato do `HTTPClient` real. Não existe um protocolo separado para "backend local";
é o mesmo `HTTPClientContract` do módulo de network.

---

## O que o backend precisa implementar

`BackendServer` (em `backend/_server.py`) implementa `execute()`, cumprindo `HTTPClientContract`
diretamente — não `handle()`. Internamente usa `Flask.test_client()` pra rotear, não `match/case`
(ver [`routes-decision.md`](routes-decision.md) para a comparação entre as duas abordagens):

```python
# backend/_server.py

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

## Setup — uma vez no `AppCoordinator`

```python
from maria_cacau.core.network import configure, LocalClient
from maria_cacau.backend._server import BackendServer

# Agora — backend local
configure(LocalClient(backend=BackendServer()))

# Futuro — HTTP real (só trocar essa linha)
# configure(HTTPClient(base_url="https://api.mariacacau.com.br"))
```

Essa é a única linha que muda no dia em que o backend deixar de rodar in-process e virar um servidor real (ex: FastAPI no Railway) — o resto da aplicação não sabe da diferença, porque só conhece `API`/`HTTPRequest`/`HTTPResponse`.
