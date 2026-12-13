# 0011 — Backend local, sem serviço online

- **Status:** aceita

## Contexto

O app precisa de acesso a dados e de regra de análise separados da camada de apresentação. Um serviço online traria
hospedagem, autenticação e custo para um app usado por uma só operação, que já guarda as credenciais na própria máquina.

## Decisão

O backend roda local, sem serviço online. Hoje roda in-process: o `LocalClient` entrega o `HTTPRequest` ao
`BackendServer` (Flask com `test_client()`), sem rede. Ele será empacotado como módulo instalável, mantendo o contrato
`HTTPRequest`/`HTTPResponse`. A estrutura está em [`backend/overview.md`](../backend/overview.md).

## Consequências

- O app não depende de rede nem de hospedagem própria para consultar a planilha.
- As credenciais ficam no storage da máquina, lidas direto pelo backend
  ([regras de dependência](../architecture/clean-architecture/overview.md#regras-de-dependência-entre-módulos)).
- A aplicação conhece só `HTTPRequest`/`HTTPResponse`, então o empacotamento do backend não altera as features.
