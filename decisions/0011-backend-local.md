# 0011 — Backend local, sem serviço online

- **Status:** aceita

## Contexto

O app precisa de acesso a dados e de regra de análise separados da camada de apresentação. Um serviço online traria
hospedagem, autenticação e custo para um app usado por uma só operação, que já guarda as credenciais na própria máquina.

## Decisão

O backend roda local, sem serviço online. É um pacote próprio, `maria-cacau-backend`, que roda no processo do app: o
`LocalClient` entrega o `HTTPRequest` ao `BackendServer` (Flask com `test_client()`), sem rede. A estrutura está em
[`backend/overview.md`](../backend/overview.md).

## Consequências

- O app não depende de hospedagem própria para consultar a planilha.
- As credenciais ficam no storage da máquina. O app as lê e envia ao backend, que as mantém só em memória
  ([como](../backend/local-integration.md#credenciais)).
- A aplicação conhece só `HTTPRequest`/`HTTPResponse`: trocar o pacote por um serviço online muda o client, não as
  features.
