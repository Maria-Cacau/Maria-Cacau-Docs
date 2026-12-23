# Backend — o que cada feature tem de próprio

> Só o que foge do [padrão](overview.md) ou precisa de um porquê. Rotas, respostas e erros estão na
> [página da API](https://maria-cacau.github.io/MC-Backend/). Feature sem nada de próprio não aparece aqui.

---

## `address` — endereço por CEP

- **Serviço:** ViaCEP. Não depende da planilha conectada.
- Resposta sem cidade ou sem UF é tratada como indisponibilidade. Rua e bairro vazios são normais: é o CEP geral de
  uma cidade.

## `auth`, `sheet` e `meta` — conexão

Guardam credencial e planilha em memória; não leem pedidos. Remover a credencial mantém a planilha escolhida, e
remover a planilha mantém a credencial.

## `orders` — pedidos

### Lista e pedido único são o mesmo recurso

`GET /orders` e `GET /orders/{number}` usam o mesmo route, service, repository e `OrderMapper`. O contrato igual é
garantia da estrutura, não disciplina. `payments` e `deliveries` são subfeatures porque têm regra ou contrato
diferente.

### "Outro Espec."

O `OrderMapper` soma aos produtos os itens da coluna "Outro Espec.", no formato `<quantidade> <nome>`, separados por
`//`. Item fora do formato é ignorado.

### `creation` — cadastro de pedido

- **O corpo descreve o pedido, não a planilha.** Não há limite de produtos nem formato de coluna no contrato: o encaixe
  é do data source ([como](data-source.md#cadastro--reserva-e-gravação)).
- **Reserva antes da gravação:** o número entra na planilha primeiro e o resto do pedido depois, na mesma linha.
- **O número nunca é apagado.** Se a gravação falhar duas vezes, a resposta é `NP02` com o número, e o pedido fica
  pendente. `POST /orders/{number}/retry` termina o pedido na mesma linha, sem corpo. Quem chama de novo é o app.
- **Pendente:** um JSON por pedido em `~/.mariacacau/backend/pending-orders`, ou no `storage_dir` do `BackendServer`. É
  escrito antes da gravação e apagado depois dela. Tem dado de cliente, por isso só o dono do arquivo lê.
- **Modalidades sem envio** (`FABRICA`, `ENTREGA` e `CASA`): endereço e telefone são opcionais.

### `conversion` — envio para a Meta

- **Serviço:** Conversions API da Meta. O número do pedido basta: o back busca, valida, envia e grava o resultado.
- **Ordem:** credencial → busca do pedido → já enviado? → validação → envio → gravação na planilha. Gravar antes
  marcaria como enviado algo que não foi.
- **Idempotente:** repetir o envio de um pedido já `Enviado` é sucesso, sem falar com a Meta. A Meta também elimina
  repetidos pelo `event_id`.
- **O que fica na planilha:** `Enviado`, ou `Teste` quando a credencial tem `test_event_code`. Recusa da Meta grava
  `Negado`. Indisponibilidade e credencial inválida não gravam nada, para não travar um pedido que pode ser reenviado.
- **Comprovante:** o log `META_CONVERSION_SENT`, com o `fbtrace_id`, é registrado antes da gravação na planilha. Se a
  escrita falhar, a prova do envio não se perde.
- **Classificação do erro da Meta:** pelo código, não pelo tipo. Limite de uso também chega como `OAuthException`.
- **UF:** sai da faixa do CEP; a da coluna Cidade só vale sem CEP válido, porque tem erros de digitação. O DF tem duas
  faixas, `70000–72799` e `73000–73699`, separadas por um trecho de Goiás.
- **Regra repetida no app:** a janela de 7 dias, os textos de status e o fuso `America/Sao_Paulo` existem também na
  tela da Meta, que avisa antes do envio. Mudar um exige mudar o outro.
