# Por que Flask com `test_client()`

> Decisão fechada sobre o roteamento do back.

O roteamento usa o Flask real, sem `app.run()`. O `BackendServer` entrega a requisição ao `test_client()`, que a
processa no mesmo processo, sem porta de rede.

| Critério | Flask com `test_client()` (escolhido) | Funções diretas com `match/case` (descartado) |
| --- | --- | --- |
| Dependência | Flask | Nenhuma |
| Rotas, parâmetros e agrupamento | Prontos (`Blueprint`, `request.args`, `before_request`) | Escritos e mantidos à mão, num `match` que cresce a cada rota |
| Tratamento de erro | Um `errorhandler` para todas as rotas | Repetido ou montado à mão |
| Virar serviço online | As mesmas rotas sobem num servidor | Reescrever o roteamento |
| Conversão | `flask.Response` → `HTTPResponse`, num lugar só | Não precisa |

O custo aceito é a dependência do Flask e a conversão da resposta, que fica toda no `BackendServer`.
