# Backend — o padrão

> Como o back é organizado e o que toda feature segue. O que uma feature tem de diferente fica em
> [`features.md`](features.md); a planilha, em [`data-source.md`](data-source.md).

---

## Contexto

O back é o pacote `maria-cacau-backend`, do repositório [`MC-Backend`](https://github.com/Maria-Cacau/MC-Backend). Ele
concentra o acesso a dados e a regra de análise. Quem o usa conhece só `BackendServer`, `HTTPRequest` e `HTTPResponse`:
colunas da planilha, `DataFrame` e serviços externos não saem do pacote.

Roda local, no processo de quem o importa, sem porta de rede ([`0011`](../decisions/0011-backend-local.md)). Como o
app o usa está em [`local-integration.md`](local-integration.md).

**Rotas, parâmetros, respostas e códigos de erro ficam na [página da API](https://maria-cacau.github.io/MC-Backend/)**,
gerada do `openapi.yaml` do repositório. Não são repetidos aqui.

---

## Camadas

```text
BackendServer.execute(HTTPRequest)
    │
    ▼
┌──────────────────┐
│ Route            │  Só HTTP: lê os parâmetros, chama o service e o mapper, devolve jsonify
└────┬─────────────┘
     ▼
┌──────────────────┐
│ Service + Mapper │  Regra de negócio e objetos de domínio; o mapper transforma em dict
└────┬─────────────┘
     ▼
┌──────────────────┐
│ Repository       │  Único lugar que conhece a fonte: colunas da planilha ou a API externa
└────┬─────────────┘
     ▼
  Data source (planilha) ou serviço externo (HTTP)
```

- **Route:** zero lógica. Não trata erro: quem falha levanta a exceção, e o servidor traduz.
- **Service:** não conhece Flask, `requests` nem o cliente da planilha.
- **Mapper:** fica no arquivo do service, como classe com `@staticmethod`
  ([exceção das convenções](../code/conventions.md#utilitários-e-mappers)).
- **Repository:** um por fonte. A feature que fala com a planilha e com um serviço tem dois, e o service orquestra.
  Converte os valores numéricos só das colunas do seu domínio.

---

## Uma feature

Organização por domínio, não por responsabilidade técnica: cada feature tem na própria pasta tudo de que precisa.

```text
features/<feature>/
├── __init__.py       # exporta só o blueprint
├── route.py
├── service.py        # service + mapper
├── repository.py     # quando há fonte de dados
├── models.py         # quando há objetos próprios
├── errors.py         # quando há erros próprios
└── response/         # quando há corpo de resposta: schema.json e example.json
```

- O blueprint é registrado no `_server.py`.
- **Subfeature:** mesmo recurso e mesmo contrato ficam juntos na raiz da feature. Regra ou contrato diferente vira pasta
  em `subfeatures/`, registrada no blueprint da feature, de quem herda o `before_request`. A subfeature importa só o
  `shared/` da feature, nunca a raiz, para não haver import circular.
- **`shared/`:** o que duas features usam fica no `shared/` do pacote; o que só as subfeatures usam, no da feature.
- **`utils/`:** normalização genérica de dado brasileiro (número, data, telefone, CEP). Regra de uma feature não entra.
- **`openapi.yaml`:** a rota nova entra nele junto com o código, usando os `schema.json` da feature. Um teste reprova
  a rota que falta no arquivo e o exemplo com código de erro que não existe.

### Contrato da resposta

- Leitura devolve `200` com corpo; ação devolve `204` sem corpo. **O status diz o resultado.**
- Dado que não foi calculado é `null`, nunca `0` ou `[]`: um zero fingiria um valor.
- A leitura devolve o dado cru. Diagnóstico e rótulo de tela são do app.

---

## Erros

Toda falha sai no mesmo formato: `code`, `user_message`, `dev_message` e o status HTTP.

| Tipo | Quem levanta | Status HTTP |
| --- | --- | --- |
| `BackendError` | A feature, no próprio `errors.py` | Na classe do erro |
| `DataSourceError` | O data source, que não conhece HTTP | Na tabela `_HTTP_STATUS`, em `errors/_mapper.py`; sem entrada, `500` |
| Qualquer outra exceção | — | `500`, com o código `SERVER_ERROR` |

- Cada feature tem o próprio prefixo de código. Cada causa que quem usa resolve de um jeito diferente tem um código.
- `user_message` é a frase que a tela mostra; `dev_message` leva o detalhe técnico para o log, sem segredo.

---

## Serviço externo

Vale para toda feature que chama uma API de fora:

- Só o repository faz a chamada, sempre com timeout.
- Os nomes do provedor param no repository ou no service: a resposta usa os nossos.
- Rede fora, timeout, limite de uso e resposta inesperada são **indisponibilidade** (`502`). Recusa do dado é outro
  erro.
- A chamada passa por uma função que, em `Environment.TEST`, usa o dublê de `testing/`. O import do dublê fica dentro
  do `if`, para não carregar em produção.

```python
def _get(url: str, timeout: tuple[float, float]) -> requests.Response:
    if runtime.environment is Environment.TEST:
        from ...testing import fake_viacep_get

        return fake_viacep_get(url, timeout=timeout)
    return requests.get(url, timeout=timeout)
```

---

## Estado e credenciais

O pacote não lê arquivo, cofre nem variável de ambiente. O que precisa chega por rota e fica **só em memória**:

| O quê | Quem guarda |
| --- | --- |
| Credencial do Google e planilha ativa | `data_source` |
| Credencial da Meta | `meta_session` |
| Ambiente e observador de logs | `runtime`, configurado pelo `BackendServer` |

A rota que depende da planilha confere a conexão no `before_request` do blueprint. As que não dependem não têm essa
conferência.

---

## Testes

Seguem [`code/testing.md`](../code/testing.md), com estas diferenças:

- `tests/` espelha `src/maria_cacau_backend/`.
- O `conftest.py` põe o ambiente de teste, zera o estado em memória a cada teste e reprova quem abrir conexão de rede.
- Os dublês dos serviços externos ficam em `testing/`, dentro do pacote: os testes de quem o usa também precisam deles.
  Os que só servem aos testes daqui ficam em `tests/mocks/`.
