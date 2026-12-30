# Convenções de Código

> Padrões de código Python fechados, aplicados em qualquer camada — não são específicos de uma
> arquitetura. Aqui é como o código dentro de cada camada é escrito. Não reabrir sem motivo claro.

---

## Decisões Fechadas — Resumo

| Decisão | Resumo |
| --- | --- |
| Arquitetura | Clean Arch + MVC + Signals |
| Contratos de camada | ABC para base com comportamento, Protocol para contratos puros |
| DTOs | `@dataclass` |
| Funções utilitárias | Funções soltas no módulo, não classes com `@staticmethod`; exceção: Mapper (ver [Utilitários](#utilitários-e-mappers)) |
| Imports internos | Relativo (`.`/`..`) dentro do mesmo pacote; absoluto só entre pacotes de topo distintos (ex.: `core/x` × `features/y`) |
| Nomeação de arquivos | `_prefixo.py` para módulo interno fora de `_internal/`; sem `_` só no que é importado direto por fora |
| Pasta `_internal/` | Nos módulos (ex.: `MC-DesignSystem`), todo arquivo ou função auxiliar de um componente vai para `_internal/`, mesmo que seja um só; no app, quando fizer sentido (ver [Pasta `_internal/`](#pasta-_internal)) |
| Métodos curtos | Um assunto por método; montagem em `_build_<parte>()`, pintura em `_paint_<parte>()` (ver [Métodos curtos](#métodos-curtos)) |
| API pública | Nome pelo que a coisa é; o que pode ser mais de um já nasce lista com `key` (ver [API que cresce](#api-que-cresce)) |
| Docstrings e comentários | Ver [`language.md`](language.md) |
| Idioma | Ver [`language.md`](language.md) |

> Decisões específicas do Design System ficam na
> [Wiki do `MC-DesignSystem`](https://github.com/Maria-Cacau/MC-DesignSystem/wiki).

---

## Strings de UI e Erros

Nunca colocar strings de UI hardcoded nas views — usar `maria_cacau/assets/strings.py`. Ao
adicionar qualquer string visível ao usuário (labels, botões, menus, diálogos), adicionar
primeiro em `strings.py` e referenciar a constante na view.

Nunca construir mensagens de erro inline — usar o fluxo de `ErrorModel` (ver seção "ErrorModel"
abaixo), não o `AppError`/`errors.py` legado.

```python
# correto
self.set_text(strings.TXT_SEM_PLANILHA)

# evitar
self.set_text("Nenhuma planilha foi selecionada.")
```

---

## Docstrings e Comentários

Ver [`language.md`](language.md#docstrings-e-comentários-independentes-de-contexto).

---

## Imports Internos

**Dentro do mesmo pacote, import relativo.** Absoluto (`from maria_cacau....`) fica reservado
para cruzar pacotes de topo distintos — ex.: `core/error/models.py` importando `mc_designsystem`
(`core/x` × `mc_designsystem`), ou uma feature importando `core/storage` (`features/y` × `core/x`). Entre duas
features (`features/auth` × `features/sheets`, ou duas sub-features de `home/`) o pacote de topo é o mesmo, mas cada
feature é um pacote próprio: vale o import absoluto.

```python
# core/network/_client.py — módulos irmãos, mesmo pacote
from . import _observability as observability
from ._request import HTTPRequest

# core/network/_observability.py — sobe um nível para outro módulo de core/
from ..observability import observability

# features/auth/data/repository.py — cruza para outro pacote (core/storage)
from maria_cacau.core.storage import SecurityStorage
```

```python
# evitar — mesmo pacote, mas com caminho absoluto
from maria_cacau.core.storage._handler import StorageHandler
```

Referência: `core/network/` é o exemplo mais consistente. Quando um módulo novo entra num pacote
existente, seguir o padrão dos vizinhos antes de copiar o de outro lugar.

---

## Nomeação de Arquivos: quando levar `_`

**Módulo interno de um pacote leva `_` no nome.** "Interno" = ninguém fora do pacote importa esse
caminho de módulo diretamente — só chega até ele pelo `__init__.py` do pacote, ou nem chega (é só
implementação usada pelos vizinhos). O `_` sinaliza isso na hora de ler o `ls`, sem precisar abrir
cada arquivo para saber se é seguro importar direto.

**Não leva `_` o módulo que precisa ser importado pelo caminho completo por um motivo estrutural
— tipicamente porque define uma classe base que código de fora sobe para *herdar*.** Instanciar
não é motivo: quem só instancia pode passar pelo `__init__.py` do pacote, então isso não força o
módulo a ficar sem `_`.

```text
core/network/
├── __init__.py
├── _client.py
├── _config.py
├── _errors.py
├── _method.py
├── _observability.py
├── _request.py
├── _response.py
└── api.py   ← sem _, porque é herdado de fora
```

Em `core/network/`, `api.py` não leva `_` porque toda feature sobe `class MinhaAPI(API):` a
partir de `from maria_cacau.core.network.api import API` — import direto, não via pacote, porque
herança não passa pelo `__init__.py`. Já `core/storage/` **não tem esse caso**: nada de fora herda
de `SecurityStorage`, só instancia — então todo o pacote fica com `_`, `security.py` incluído:

```text
core/storage/
├── __init__.py
├── _cache.py
├── _events.py
├── _file.py
├── _handler.py
├── _index.py
├── _keychain.py
├── _location.py
└── _security.py   ← com _, mesmo sendo a fachada
```

Quem consome importa pelo pacote (`from maria_cacau.core.storage import SecurityStorage`), não
pelo módulo: ser importado de fora não é um motivo estrutural para tirar o `_`.

**Contraexemplo, para não confundir:** `core/error/errors.py` e `core/error/models.py` estão sem
`_`, mas só são consumidos via `core/error/__init__.py`. Não é padrão a copiar — ao escrever
código novo, seguir `core/network/`, não `core/error/`.

Empacotar por tipo/forma (`types/`, `handlers/`) em vez de por colaboração não é o critério: a
pasta existe quando há colaboração própria dentro dela, não para agrupar "todos os handlers".

### Pasta `_internal/`

**Nos módulos, como o `MC-DesignSystem`, é regra para todo componente: arquivo ou função auxiliar
fica numa subpasta `_internal/`, desde o primeiro.** Não existe número mínimo: um componente com um
único arquivo auxiliar também cria a pasta. Assim todos ficam organizados do mesmo jeito, só aparece
o que se usa de fora, e ninguém precisa mover arquivo quando o componente cresce. Método privado da
própria classe continua nela.

**No app, usar quando fizer sentido.** O app é organizado por feature, e nessa arquitetura nem sempre
há uma parte interna para separar. Quando houver, como numa feature modularizada com peças que só ela
usa, a pasta segue as mesmas regras abaixo.

Com um arquivo só:

```text
components/containers/
├── __init__.py
├── container.py    ← público: DSContainer
└── _internal/
    ├── __init__.py
    └── card_paint.py
```

Com vários:

```text
components/tables/
├── __init__.py
├── table.py        ← público: DSTable
├── types.py        ← público
└── _internal/
    ├── __init__.py
    ├── cells.py    ← sem _, a pasta já diz que é interno
    ├── model.py
    ├── sizing.py
    └── ...
```

- **O `_` fica na pasta**, não nos arquivos dentro dela.
- **Só a própria biblioteca importa dela.** Outro componente pode reaproveitar uma parte, como a
  `DSTable`, que desenha o cartão com `containers/_internal/card_paint.py`. Quem usa a biblioteca
  nunca importa.
- **O que vários componentes usam não é interno de nenhum:** vai para `shared/`, ao lado de
  `components/` (ver [Pasta `shared/`](#pasta-shared)).
- **Um nível só.** `_internal/` não tem subpasta; se precisar, o componente está grande demais.
- **O `__init__.py` da pasta não exporta nada.** Teste pode importar pelo caminho completo.

No app, pacote em que quase tudo é interno atrás do `__init__.py`, como `core/network/` e
`core/storage/`, continua com `_nome.py`.

`_internal/` é o nome usado por bibliotecas Python conhecidas (pip, Pydantic).

No `MC-DesignSystem` ainda há componentes com `_nome.py` ao lado do módulo público, como
`icons/_icon_paint.py`. Não é padrão a copiar: cada um passa para `_internal/` quando for revisado.

### Pasta `shared/`

**Nos módulos, o que mais de um componente usa fica em `shared/`, ao lado de `components/`.** É o
caso de um mixin genérico, como `DSRoundable` (cantos arredondados), ou de um desenho comum, como
`box_paint.py`, usado pelo badge e pelo cartão.

```text
mc_designsystem/
├── tokens/
├── shared/
│   ├── __init__.py     ← exporta o que é público (DSRoundable)
│   ├── roundable.py
│   └── box_paint.py
└── components/
```

- **Só o que é genérico.** Um mixin que nasce de outro contexto fica junto dele: `DSPaletteable`
  continua ao lado da paleta.
- **Não existe `components/_internal/`.** O `_internal/` é sempre de um componente.

### `__init__.py` como superfície pública

Um pacote com backends internos e uma fachada (ex.: `core/storage/`: `FileStorage` e
`KeychainStorage` por baixo, `SecurityStorage` como fachada) só exporta em `__all__` o que quem
consome de fora realmente deveria instanciar. Os internos continuam importáveis pelo caminho
completo do módulo — Python não tem privado de verdade — mas isso é para teste chegar neles, não
para uso normal.

```python
# core/storage/__init__.py
from ._cache import CacheStorage
from ._handler import StorageHandler
from ._location import StorageLocation
from ._security import SecurityStorage

__all__ = ['StorageHandler', 'SecurityStorage', 'CacheStorage', 'StorageLocation']
# FileStorage e KeychainStorage não entram — instanciar um deles direto pula o resolver,
# o índice e o fallback que a fachada garante.
```

---

## Métodos curtos

**Um método cuida de um assunto.** Quem lê o `__init__` ou o `paintEvent` vê as etapas pelo nome e só abre a que
interessa. Acima de umas 35 linhas, confira se há mais de um assunto ali.

- **Montagem de tela:** cada parte vai para `_build_<parte>()`, que devolve o widget ou monta o layout.
- **Pintura:** cada parte desenhada vai para `_paint_<parte>()`.
- **Cálculo no meio da pintura** (achar um trecho, cortar um texto) vira método próprio, que devolve o valor.

```python
# evitar: o __init__ configura cada widget linha a linha
self._links_label = QLabel()
self._links_label.setWordWrap(True)
self._links_label.linkActivated.connect(self._on_link_activated)
...

# correto: o __init__ diz o que existe, e o método diz como
self._links_label = self._build_links_label()
self._build_layout()
```

Não quebrar só pelo tamanho: um método longo que faz uma coisa só, como preencher uma tabela de valores, fica inteiro.

---

## API que cresce

**O nome diz o que a coisa é, não o caso que a pediu, e o que pode ser mais de um já nasce lista.** Passar de um para
vários depois de lançado quebra quem usa.

```python
# evitar: preso a um caso e a um botão só
field.set_empty_action(lambda text: f"Adicionar {text}")
field.empty_action_triggered.connect(on_add)

# correto: quantos forem, cada um com a sua key
field.set_ctas([DSSelectCTA("add", lambda text: f"Adicionar {text}")])
field.cta_triggered.connect(on_cta)  # recebe a key e o texto digitado
```

Trocar a lista inteira já adiciona e remove: não precisa de `add_` e `remove_`. Um comportamento novo entra como campo
opcional do item, com um padrão que mantém o que existe.

---

## Validar antes de alterar

**Tudo o que pode falhar roda antes da primeira mudança de estado:** validação e callback de quem usa. Assim, um erro não
deixa o objeto pela metade.

```python
def set_ctas(self, ctas: Sequence[DSSelectCTA]) -> None:
    if len({cta.key for cta in ctas}) != len(ctas):
        raise ValueError("Duplicate CTA keys")
    self._ctas = tuple(ctas)
```

---

## Trecho de texto sem diferenciar maiúsculas

**`lower()` pode mudar o tamanho do texto** (`İ`), e a posição achada nele não serve no original. Procure direto no
original:

```python
found = re.search(re.escape(term), name, re.IGNORECASE)
start, end = found.span() if found else (0, 0)
```

---

## Signals como Delegates

A View nunca expõe widgets internos. Expõe signals com nome de domínio:

```python
# Errado
view.button.clicked.connect(...)

# Correto
view.cadastro_solicitado.connect(...)
view.formulario_limpo.connect(...)
```

Comunicação entre sub-features passa pelo Controller pai como mediador.

---

## Contratos de Camada

### ABC — para base com comportamento compartilhado

```python
from abc import ABC, abstractmethod

class BaseView(QWidget, ABC):
    @abstractmethod
    def setup_ui(self) -> None: ...
```

Usado quando a classe base tem implementação real que as subclasses herdam.

### Protocol — para contratos puros entre camadas

```python
from typing import Protocol

class CadastroRepository(Protocol):
    def get_dates(self) -> dict: ...
    def get_data(self, col: str, date: str) -> list: ...
```

Usado quando só há contrato, sem implementação. A classe que implementa não precisa saber que o Protocol existe.

Os dois podem coexistir — cada um no lugar certo.

---

## Utilitários e Mappers

Função utilitária sem estado é **função solta no módulo**, nunca classe com `@staticmethod` só
para ganhar namespace. **Exceção: Mapper.** Um Mapper é uma classe que agrupa conversões sem
estado como `@staticmethod` — o nome da classe é o namespace (`OrderMapper.to_model(row)`) e as
conversões auxiliares ficam como `@staticmethod` privados dela.

```python
# solta — utilitário comum
def format_phone(raw: str) -> str: ...

# Mapper — a única forma aceita de classe só com @staticmethod
class OrderMapper:
    @staticmethod
    def to_model(row: Series) -> Order:
        return Order(meta=OrderMapper._meta(row))

    @staticmethod
    def _meta(row: Series) -> Meta: ...
```

---

## DTOs entre Camadas

`@dataclass` para dados que atravessam camadas — equivalente a `struct` no Swift:

```python
from dataclasses import dataclass

@dataclass
class NovoPedido:
    numero: int
    cliente: str
    total: float

    @classmethod
    def from_entity(cls, entity: PedidoEntity) -> "NovoPedido":
        return cls(
            numero=int(entity.numero),
            cliente=entity.cliente,
            total=float(entity.valor_total),
        )
```

- `@classmethod` com `from_` = construtor alternativo (equivalente ao `init` secundário do Swift)
- `@dataclass(frozen=True)` = imutável (equivalente ao `let`)
- Métodos utilitários simples são permitidos; lógica de negócio não

---

## ErrorModel (`core/error/`)

Os erros do backend (`BackendError`) e do data source (`DataSourceError`) seguem o mesmo contrato: `code`,
`user_message`, `dev_message`. A camada de `presentation/` converte para popup sem saber a origem do erro.

`ErrorModel` usa duck typing — `from_error(err)` aceita qualquer objeto com esses três campos, sem exigir herança (nem
`DataSourceError` nem `BackendError` herdam de `ErrorModel`). Expõe `to_popup() → DSDialogModel`.
