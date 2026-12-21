# Endpoint de back

Como um endpoint novo do `backend/` sai do card e chega à `develop`. O desenho é aprovado pelo dono do projeto
antes do código: o back chama serviços externos, e os caminhos de falha se decidem no desenho.

## Etapas

O card leva três to-dos, marcados quando cada etapa fecha. Um card só cobre as três.

| To-do | O que fecha | Quem aprova |
| --- | --- | --- |
| Arquitetura | Nome da rota, feature que é dona dela, provedor externo e o fluxograma | Dono do projeto |
| Payload | Requisição, resposta de sucesso e tabela de erros | Dono do projeto |
| Código | Entrega e testes unitários na `develop` | Review dos PRs |

Nenhum código é escrito antes de Arquitetura e Payload aprovados. O fluxograma e o payload aprovados ficam no card.

## Arquitetura

- **Rota:** o nome descreve o recurso, não a tela que a usa, para outra funcionalidade poder reaproveitar.
- **Serviço externo:** antes de escolher, chamar de verdade e anotar o que ele responde no sucesso, no dado
  inexistente, na entrada inválida e fora do ar.
- **Fluxograma:** o que o back faz, da chamada à resposta, sem telas. Toda chamada externa aparece, com o caminho de
  cada erro e o código dele.

## Payload

- Campos com nomes nossos, em inglês, e não os do provedor.
- O back devolve o que foi combinado. Ajuste para a tela é do app.
- Decidir no desenho: campo ausente, timeout, nova tentativa e cache.
- Erros no contrato padrão (`code`, `user_message`, `dev_message`), descrito em
  [`backend/overview.md`](../backend/overview.md#decisões-arquiteturais). Cada causa que quem usa resolve de um jeito
  diferente tem o próprio código.
- Resposta inesperada do provedor é tratada como indisponibilidade. Não há teste automático contra o serviço real.

## Código

- **Branch:** épico com o nome da feature do back (`epic/backend-<feature>`), que entra na `develop`. O épico do app
  que consome a rota recebe por sync.
- **PRs:** a entrega e os testes em [PRs empilhados](git.md#prs-empilhados). O PR de testes espera a aprovação dos
  dois, porque faz parte da entrega.
- **Cenários:** os de um endpoint são testes unitários, com um dublê do serviço em `maria_cacau/testing/`. Não vão para
  a base de cenários de teste, que descreve o uso do app.
- **Evidência:** a rota chamada pelo `BackendServer`, com o sucesso e cada erro.
- **Site de ajuda:** todo código de erro novo entra no `docs/erros.yml` da wiki do app, na branch `pr-<número>` do PR
  que leva a épica para a `develop`. Código que nenhuma tela mostra vai em `fora_da_tela`, com o motivo. Sem isso, o
  job `Docs` falha.
