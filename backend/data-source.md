# Data source — a planilha

> Como o back lê e escreve na planilha do Google. As camadas acima dele estão em [`overview.md`](overview.md).

Os repositories conhecem só o `DataSourceProtocol`: a entrada e a saída são dicionários com nome de coluna, nunca linha
e coluna. É o que permite trocar a planilha por outra fonte sem mexer nas features.

---

## GoogleSheetsDataSource

Vive em `data_source/_google_sheets.py`. Singleton exposto como `data_source: Final` no `__init__.py` do pacote.

**Métodos públicos (DataSourceProtocol):**

| Método | Descrição |
| --- | --- |
| `is_ready() -> bool` | True quando `_vm` está instanciado (credenciais + sheet setados) |
| `set_credentials(credentials)` | Autentica com dict da service account; cria `_vm` se a planilha já estiver definida |
| `clear_credentials()` | Limpa `_client` e `_vm` da memória; mantém `_sheet_id` |
| `clear_sheet()` | Limpa a planilha ativa da memória; mantém as credenciais |
| `set_sheet(sheet_id)` | Guarda sheet em memória e dispara prewarm; cria `_vm` se o client já estiver definido |
| `fetch_orders_by_date(date)` | Delega para `_vm.fetch({date})` + aplica `SheetNormalizer.normalize()` |
| `fetch_orders_by_period(start, end)` | Delega para `_vm.fetch(date_range)` + aplica `SheetNormalizer.normalize()` |
| `fetch_order_by_number(number)` | Busca exata por chave (número do pedido). Devolve `dict \| None`; `None` se não encontrado |
| `reserve_order(order) -> str` | Grava o próximo número na primeira linha vazia e devolve o número |
| `reserve_replacement(number, order) -> str` | O mesmo para uma reposição, com o próximo sufixo do pedido original |
| `write_order(number, order)` | Grava o pedido na linha já reservada, valores e fórmulas numa chamada só |
| `update_order(number, fields)` | Atualiza campos de um pedido existente. Valida `fields` contra `WRITABLE_COLS` antes de tocar na planilha |

---

## Escrita — `update_order`

O contrato é **agnóstico de qual
feature está escrevendo** — o data source não sabe que a Meta existe, nem sabe o que é um
cadastro de pedido. Ele só sabe: registros têm uma chave, campos têm um nome lógico, e um
conjunto fixo de campos pode ser alterado.

```python
def fetch_order_by_number(self, number: str) -> dict | None: ...

def update_order(self, number: str, fields: dict[str, str]) -> None:
    """Atualiza campos de um pedido existente, identificado pelo número. Só aceita chaves de
    WRITABLE_COLS — nunca altera a coluna PEDIDO, nunca cria linha nova."""
```

**Por que não `write(row, col, value)`.** Linha e coluna são
vocabulário de planilha. O dia em que o Sheets for trocado por um banco, não existe "linha 221,
coluna DC" — todo chamador teria que ser reescrito. Falar em chave de domínio + nome de coluna é o
que torna a troca de fonte transparente para quem consome o data source.

**A linha é sempre conferida antes da escrita.** `update_order` resolve a posição da linha
pela chave *no momento de escrever*, não recebe um índice de uma chamada anterior a
`fetch_order_by_number`. Protege contra a linha ter mudado de posição entre a busca e o clique
(reordenação, inserção de linha) — e, como efeito colateral, uma linha órfã sem a chave preenchida
não pode ser alvo de escrita.

**`WRITABLE_COLS`, em `sheet_mapper.py`, é a única proteção contra escrita ampla.** A planilha é
operada por pessoas o dia inteiro; um `update` genérico seria risco desproporcional. Cada feature
que passa a escrever um campo novo adiciona a coluna à lista — hoje `META_STATUS` e
`META_SENT`. `update_order` recusa o lote inteiro se qualquer campo estiver fora da lista, antes
de fazer qualquer chamada à API.

**Validação do valor (não da coluna) fica fora do data source.** O vocabulário aceito num campo —
por exemplo, que `Meta Status` só aceita `Enviado`/`Negado`/`Teste`/`Ignorado` — é regra de
domínio de quem escreve, não da fonte de dados, e mora na feature que a possui.

**Nomes alternativos de coluna.** `COLUMN_ALIASES` (`sheet_mapper.py`) mapeia nomes alternativos
para o canônico — hoje `"data postagem" → data`. É usado em dois lugares, para achar a coluna e
para nomear a chave do dict: `_SheetsViewModel._find_col` e `SheetNormalizer._RENAMES`. Os títulos
são comparados já normalizados (`_utils.normalize_header`: minúsculas, espaços e quebras de linha
colapsados). Sem a coluna de data, o `fetch` levanta `SheetColumnNotFoundError` (`DS19`, `502`) —
nunca lê a planilha inteira como fallback.

**Escrita confere coluna e linha numa só leitura**. O cabeçalho e as linhas
ficam em cache e a planilha é editada à mão. Antes do `batch_update`, `_locate_for_write` faz **um**
`batch_get` com o título das colunas de destino, o título da coluna `PEDIDO` e a célula `PEDIDO` da linha
conhecida. Título que não bate (coluna inserida ou movida com o app aberto) recarrega o cabeçalho e
descarta as linhas conhecidas; linha que não bate é localizada de novo. Sem a conferência da coluna, o
envio gravaria `Enviado` e a data sobre outra coluna. O `_load_schema` preenche os índices antes de marcar
o cabeçalho como carregado — o prewarm roda fora do lock.

---

## Cadastro — reserva e gravação

O encaixe do pedido nas colunas fica em `data_source/_order_row.py`.

- **Número novo:** o do último pedido `,0`, mais 1. Reposição (`,1`, `,2`) não conta: ela fica no fim da aba com o
  número de um pedido antigo, e seguir dela repetiria um número.
- **Reservas ao mesmo tempo:** a reserva leva um marcador (`developerMetadata`) com id tirado do número. O Google recusa
  o segundo marcador igual, e quem perdeu lê a coluna de novo. O marcador sai na gravação do pedido.
- **Linha de outro pedido:** se a linha do número já tem outro comprador, ou foi apagada, nada é gravado.
- **Produtos:** os 7 primeiros vão para as colunas de produto; os demais, para "Outro Espec.".
- **Limites da planilha**, recusados antes da reserva: mais de 6 parcelas (`DS23`) e reposição depois do `,8` (`DS24`).

---

## Cota

**Custo de cota — cache da aba e das linhas**. A cota do Sheets conta
**chamadas**, não volume — então o que importa é quantas requisições cada ação faz:

| Onde | Como | Por quê |
| --- | --- | --- |
| `_SheetsViewModel.database` | A aba (`gspread.Worksheet`) é aberta uma vez e reaproveitada | Abrir custa 2 leituras de metadado (planilha + aba) e o objeto não mantém conexão, só o endereço. O `gspread` monta os ranges pelo **título** da aba, então qualquer `APIError` (ex.: aba renomeada) descarta o cache via `on_api_error()` no `handle_api` |
| `_SheetsViewModel._rows` | Número de pedido normalizado → linha, preenchido ao achar a linha pela coluna `PEDIDO` | Evita reler a coluna inteira |
| `fetch_by_order_number` | Com linha conhecida, lê só ela e confere a coluna `PEDIDO`; se não bate, volta para a busca pela coluna | Dado sempre atual (nada do pedido fica em cache, só a linha) e pega planilha reordenada |
| `update_order` | Com linha conhecida, confere a **célula** `PEDIDO` dela (1 leitura) antes do `batch_update`; se não bate, localiza de novo | Entre a releitura e a escrita há a chamada à Meta — gravar na linha errada marcaria outro pedido |

O log `DATA_SOURCE_API` (`reads=`/`writes=` por request) conta as chamadas, envolvendo o
`http_client.request` do `gspread` em `_usage.py` e registrando no `after_request` do `_server.py`:

| Ação | Chamadas à API |
| --- | --- |
| `GET /orders/<pedido>` | 2 leituras (1 se o pedido já foi buscado) |
| `PUT /orders/<pedido>/conversion` | 2 leituras + 1 escrita |

Não há retry automático em `429`.

Os erros da planilha têm o prefixo `DS` e estão na [página da API](https://maria-cacau.github.io/MC-Backend/).

---

## Convenções da planilha

- **Escopo:** `spreadsheets` (leitura e escrita), pedido na hora de autenticar. A credencial em si não guarda escopo.
- **Datas:** `DD/MM/YY` ou `DD/MM/YYYY`. Ordenação sempre via `to_datetime`, nunca pelo texto.
- **Slots:** `PAYMENT_SLOTS` e `PRODUCT_SLOTS`, em `sheet_mapper.py`, são a única fonte de quantos produtos e parcelas
  cabem numa linha.
- **Títulos inconsistentes:** o `SheetNormalizer` traduz os títulos reais para os nomes dos enums. Quem consome nunca vê
  o título torto.
