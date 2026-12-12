# Network — Backlog e Setup Pendente

> Pontos de extensão futuros do módulo `core/network/` e passo de setup ainda não aplicado.
> Módulo em si: `overview.md`.

---

## O que fica de fora (por ora) e onde entra depois

| Funcionalidade | Onde entra quando precisar |
|---|---|
| `HTTPClient` (implementação HTTP real via httpx) | Ainda não implementado — hoje só existe `LocalClient`. Entra quando o backend virar remoto, ver [`backend/shared-domain-future.md`](../../backend/shared-domain-future.md) |
| `base_url` por endpoint (ex: baixar de um CDN) | Não existe hoje no `api.py` real — precisaria de um parâmetro/override em `API` |
| Retry automático | `middlewares` no `HTTPClient` |
| Auth / token refresh | Middleware de response ou `default_headers` |
| Logging de requests | Middleware de request |
| Certificate pinning | `httpx.Client` com `ssl=` customizado |
| Async/await | `httpx.AsyncClient` — só muda `_client.py` |
| Timeout configurável | Parâmetro em `HTTPClient.__init__` |
| Suporte a listas em `entity()` | Overload de `entity(cls, many=True)` |

---

## Adicionando httpx no projeto

No `pyproject.toml`, em `[project] dependencies`:

```toml
dependencies = [
    "PyQt6",
    "pandas",
    "openpyxl",
    "gspread",
    "matplotlib",
    "seaborn",
    "httpx",      # ← adicionar
]
```

Depois rodar `pip install -e .`.
