# Empacotar `core/storage/` (Ideia Futura, Não Adotada)

> Registro de uma pergunta levantada e respondida durante a implementação do Storage seguro
> (demanda [`meta-conversions-api`](https://github.com/Maria-Cacau/Maria-Cacau-Study/blob/main/demandas/meta-conversions-api/README.md), etapa 0).
> Não implementar agora — o gatilho de quando reconsiderar está descrito abaixo.

---

## A pergunta

Ao revisar `core/storage/`, surgiu a ideia de criar uma pasta (`types/` ou `handlers/`) reunindo
`_security.py`, `_cache.py` e `_file.py`, por serem "tipos de gerenciador de armazenamento".

## Por que não

Agrupar por **forma** (todos implementam `StorageHandler`) é um critério mais fraco que agrupar
por **colaboração** (quem trabalha junto pra resolver um problema). Pastas como `types/`,
`handlers/`, `utils/`, `managers/` tendem a virar gaveta — o nome não diz o que tem dentro até
abrir. O projeto já rejeita esse critério numa escala maior: Clean Architecture aqui é vertical,
por feature (`domain/data/presentation`), não horizontal (não existe `repositories/` global) — ver
[`architecture/clean-architecture/overview.md`](../architecture/clean-architecture/overview.md).

Olhando por colaboração, `_cache.py` e `_security.py` não são pares de `_file.py`/`_keychain.py`:
- **`_cache.py`** e **`_security.py`** são os dois backends que quem consome de fora realmente
  escolhe e instancia.
- **`_file.py`, `_keychain.py`, `_index.py`, `_location.py`, `_events.py`** não são escolhidos por
  ninguém — existem só porque `_security.py` precisa deles. `FileStorage` e `KeychainStorage` não
  têm valor sozinhos, fora da fachada.

Uma pasta "types" misturaria essas duas categorias, que já estão certas — só que sem pasta.

## O precedente que já existe: `backend/data_source/errors/`

É o caso real de subpasta no repositório, e faz sentido porque tratamento de erro é um eixo
**ortogonal** — alguém lendo "como a planilha é lida" pode pular `errors/` inteiro sem perder o
fio.

`core/network/` (8 arquivos, tamanho parecido com `storage/`) fica **plano** — porque lá os 8
arquivos não são um eixo separado, são as partes de uma coisa só. `data_source/` também mantém
`_normalizer.py`, `_utils.py`, `_viewmodel.py` soltos ao lado de `_google_sheets.py`, mesmo sendo
"helpers internos dele" — não ganharam pasta por isso.

`core/storage/` está mais perto do caso `network/` do que do caso `errors/`: os arquivos internos
da fachada não são um assunto separado, são a implementação de uma coisa só.

---

## Quando reconsiderar

**Gatilho:** se `SecurityStorage` ganhar um terceiro backend, mais regras de resolução, ou testes
dedicados o bastante para pesar na leitura do nível de cima do pacote.

Nesse ponto, o corte não seria "tipos de storage" — seria isolar só a plumbing interna da fachada,
no mesmo espírito de `errors/`:

```
core/storage/
├── __init__.py
├── _cache.py            ← fica no nível de cima, é backend de primeira classe
├── _handler.py           ← fica no nível de cima, é o contrato
├── _security.py          ← fica no nível de cima, é a fachada
└── _security_internals/  ← nome ilustrativo — só o que existe para a fachada funcionar
    ├── _file.py
    ├── _keychain.py
    ├── _index.py
    ├── _location.py
    └── _events.py
```

## Por que só nesse ponto

Empacotar antes de sentir esse peso seria estrutura por precaução, não por necessidade — o mesmo
critério que o projeto já aplica em [`demandas/storage-refactor/README.md`](https://github.com/Maria-Cacau/Maria-Cacau-Study/blob/main/demandas/storage-refactor/README.md) (contrato não ganha
`retrieve_all`/`save_changes` até haver uso real) e em [`backend/shared-domain-future.md`](../backend/shared-domain-future.md) (não
formalizar contrato em pacote separado antes da migração que o justifica).

---

## Referências

- `maria_cacau/core/storage/` — estado atual
- `maria_cacau/backend/data_source/errors/` — o precedente de subpasta por eixo ortogonal
- `maria_cacau/core/network/` — o precedente de pacote plano, mesmo tamanho
- [`code/conventions.md`](conventions.md) — nomeação de arquivo (`_prefixo.py`) e imports internos
