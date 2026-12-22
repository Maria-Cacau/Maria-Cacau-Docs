# Como o app usa o back

> A ligação entre o app e o pacote `maria-cacau-backend`. O módulo de network está em
> [`networking/overview.md`](../architecture/networking/overview.md); o pacote por dentro, em [`overview.md`](overview.md).

---

## Montagem

Uma vez, no `AppCoordinator`:

```python
from maria_cacau_backend import BackendServer, Environment

configure(LocalClient(BackendServer(Environment(ENVIRONMENT), observability)))
```

O app entrega ao pacote o ambiente (`prod` ou `test`) e o observador, que recebe os eventos de log do back.

## `LocalClient`

É a implementação de `HTTPClientContract` que fala com o pacote. Converte a requisição e a resposta entre os tipos do app
e os do pacote, e registra cada chamada no log. É o único lugar de `core/network/` que importa o pacote.

O resto do app conhece só `API`, `HTTPRequest` e `HTTPResponse`. Se o back virar um serviço online, muda o client.

## Credenciais

O pacote não lê o storage do app. O app guarda as credenciais e as envia por rota:

| Credencial | Quando é enviada |
| --- | --- |
| Google e planilha ativa | Na abertura do app e quando mudam |
| Meta | Na primeira entrada na área da Meta; de novo só se o certificado mudar |

As duas saem do mesmo arquivo, o certificado que a pessoa escolhe no app: o JSON da service account do Google com um bloco
opcional da Maria Cacau.

```json
{
  "type": "service_account",
  "...": "demais campos do Google",
  "maria_cacau": {
    "meta": { "access_token": "...", "dataset_id": "...", "test_event_code": null }
  }
}
```

O `AuthRepository` tira o bloco antes de autenticar e salvar, então a credencial do Google guardada fica igual ao arquivo
original. Bloco `meta` sem `access_token` ou `dataset_id` é recusado (`AUTH002`) e nada é gravado. Remover as credenciais
apaga também as da Meta.

## Troca de versão

A versão é fixa no `pyproject.toml` do app (`maria-cacau-backend==X.Y.Z`). O app só troca quando precisa de algo novo.
Mudança que quebra o contrato sai como versão major do pacote.

Para provar no app uma mudança ainda não publicada, usa-se a pre-release do workflow `dev-release` do MC-Backend.

## Testes do app

Os dublês da planilha, da Meta e do ViaCEP vêm de `maria_cacau_backend.testing`. O app não mantém cópias.
