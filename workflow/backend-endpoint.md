# Endpoint de back

Como um endpoint novo do [`MC-Backend`](https://github.com/Maria-Cacau/MC-Backend) sai do card e chega ao app. O
desenho é aprovado pelo dono do projeto antes do código: o back chama serviços externos, e os caminhos de falha se
decidem no desenho.

## Etapas

O card leva três to-dos, marcados quando cada etapa fecha. Um card só cobre as três.

| To-do | O que fecha | Quem aprova |
| --- | --- | --- |
| Arquitetura | Nome da rota, feature que é dona dela, provedor externo e o fluxograma | Dono do projeto |
| Payload | Requisição, resposta de sucesso e tabela de erros | Dono do projeto |
| Código | Entrega e testes unitários na `main` do MC-Backend, pelo épico | Review dos PRs |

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
  [`backend/overview.md`](../backend/overview.md#erros). Cada causa que quem usa resolve de um jeito
  diferente tem o próprio código.
- Resposta inesperada do provedor é tratada como indisponibilidade. Não há teste automático contra o serviço real.

## Código

- **Branch:** o MC-Backend não tem `develop`. Entrega com mais de um PR sempre nasce numa `epic/<feature>`, criada da
  `main`: a entrega e os testes entram nela, e um PR do épico leva o conjunto para a `main`. Mudança de um PR só, como
  uma correção, sai da `main` e volta para ela.
- **Grafo (`graphify-out`):** não aparece nos PRs para o épico. Sobe atualizado uma vez, no PR do épico.
- **Estrutura:** a do [padrão do back](../backend/overview.md#uma-feature), com a rota descrita no `openapi.yaml`.
- **PRs:** a entrega e os testes em [PRs empilhados](git.md#prs-empilhados), com o épico como base. O PR
  de testes espera a aprovação dos dois, porque faz parte da entrega.
- **Cenários:** os de um endpoint são testes unitários, com um dublê do serviço em `testing/`, dentro do pacote. Não
  vão para a base de cenários de teste, que descreve o uso do app.
- **Evidência:** a rota chamada pelo `BackendServer`, com o sucesso e cada erro.
- **Documentação:** rota, resposta e erros ficam no `openapi.yaml`. Em [`backend/features.md`](../backend/features.md)
  entra só o que a feature tem de diferente do padrão.
- **Release:** o tipo no título do PR para a `main` (`MINOR` numa rota nova) publica o pacote e a página da API.

## No app

- O PR que consome a rota troca a versão do pacote no `pyproject.toml`
  ([como](../backend/local-integration.md#troca-de-versão)).
- **Site de ajuda:** todo código de erro novo entra no `docs/erros.yml` da wiki do app, na branch `pr-<número>` desse
  PR. Código que nenhuma tela mostra vai em `fora_da_tela`, com o motivo.
