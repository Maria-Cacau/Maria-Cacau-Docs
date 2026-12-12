# Shared Domain — MCDomain (Ideia Futura)

> Documento de referência para uma decisão arquitetural futura.
> Não implementar agora — contexto e gatilho de quando fazer estão descritos abaixo.

---

## O Problema

Tanto o `backend/` quanto as `features/` precisam conhecer os models que trafegam entre eles.

O backend serializa `Order`, `Payment`, `Customer` etc. para JSON. A app recebe esse JSON e precisa desserializar para objetos Python. Se os models forem definidos em dois lugares, qualquer mudança de campo exige atualização em ambos — duplicação real de conhecimento.

---

## A Distinção Importante

Há dois tipos de modelo no sistema:

| Tipo | Dono | Exemplo |
|---|---|---|
| **Entity / wire model** | Compartilhado (contrato entre os dois lados) | `Order`, `Customer`, `Payment` |
| **View-model** | Exclusivo da feature (orientado à UI) | `OrdersModel` com `chartData`, `report` |

O MCDomain resolveria apenas os *entity models* — os view-models continuam na feature.

---

## Solução Atual (na prática, não import direto)

> Corrigido em 23/08/2026 após checar o código real: a app **não** importa models do backend
> diretamente — isso violaria a regra de dependência (`features/` só importa de `core/`,
> `design_system/`, `assets/`, nunca de `backend/`, ver [`overview.md`](overview.md)). A ideia de "importar
> direto por estarem no mesmo processo" nunca foi implementada.

O que acontece de fato: cada feature declara seu próprio dataclass local (ex: `DeliveriesSummary`,
`PendentOrder` em `delivery/domain/models.py`) e um `Mapper.from_response(response: HTTPResponse)`
que faz o parse manual do JSON pro dataclass local:

```python
# delivery/data/mapper.py
class DeliveriesMapper:
    @staticmethod
    def from_response(response: HTTPResponse) -> DeliveriesSummary:
        data = response.json()
        deliveries = [DeliveryCount(**item) for item in data["deliveries"]]
        return DeliveriesSummary(unique=data["unique"], total=data["total"], deliveries=deliveries)
```

Ou seja: a duplicação de conhecimento entre o `Order` do backend e o model equivalente na feature
**já existe hoje**, por design — é o preço da isolação entre `features/` e `backend/`. Não é algo
que só passa a existir quando o backend virar remoto.

---

## Quando Criar o MCDomain

**Gatilho:** quando o backend virar FastAPI remoto (Railway) — plano completo dessa migração
(banco de dados, telas prioritárias, abordagem incremental) em [`demandas/database-migration-planning.md`](https://github.com/Maria-Cacau/Maria-Cacau-Study/blob/main/demandas/database-migration-planning.md).

Nesse momento, o `backend/` e a app PyQt6 serão projetos separados. A app vai consumir JSON HTTP de um servidor real. Para não duplicar os models, faz sentido um pacote Python independente:

```
maria-cacau-domain/        ← novo repo ou subpacote
├── models/
│   ├── order.py           # Order, Customer, Receiver...
│   ├── delivery.py        # Delivery, DeliveryType...
│   └── payment.py         # Payment, Installment...
└── __init__.py
```

Ambos os projetos adicionariam `maria-cacau-domain` como dependência.

---

## Por Que Só Na Migração

- **Agora:** a duplicação existe, mas é pequena (poucas features, poucos campos por model) e o
  `Mapper.from_response()` já isola o parse do JSON num único lugar por feature — o custo de criar
  um pacote novo não compensa ainda.
- **No futuro remoto:** a fronteira física (rede) + o crescimento do número de features tornam a
  duplicação mais cara de manter — nesse ponto formalizar o contrato como pacote separado compensa.
- **Linguagem diferente:** se uma nova app vier em outra linguagem, o mesmo repo pode gerar um módulo para aquela linguagem (via OpenAPI codegen, Protobuf, etc.) — a fonte de verdade do contrato continua centralizada.

---

## Referências

- `maria_cacau/backend/features/orders/shared/models.py` — models atuais do backend
- [`backend/overview.md`](overview.md) — arquitetura geral do módulo backend
- [`backend/routes-decision.md`](routes-decision.md) — decisão Flask in-process
