# Fluxo de git

Como o trabalho vira branch, PR e merge nos repositórios da Maria Cacau. O script `check_pr.py` da
skill `git-flow` confere título, corpo e labels; quando ele e esta página divergem, os dois são
corrigidos no mesmo PR.

## Branches

| Branch | O que é | Criada a partir de | PR vai para |
| --- | --- | --- | --- |
| `main` | Produção | — | — |
| `develop` | Integração | `main` | `main` (release) |
| `epic/<nome>` | Uma frente maior de trabalho (ex.: `epic/design-system`) | `develop` | `develop` |
| `feature/<nome>` | Comportamento novo | A base para onde volta (`develop` ou `epic/<nome>`) | Essa base |
| `fix/<nome>` | Correção | Igual à feature | Essa base |
| `test/<nome>` | Só testes | Igual à feature, ou a branch de trabalho que ela testa | Essa base |
| `refactor/<nome>`, `docs/<nome>` | Sem mudança de comportamento / só docs | Igual à feature | Essa base |
| `ci/<nome>` | Workflows, CI, configuração do repo | `main` | `main` |
| `release/X.Y.Z` | Aberta pelo workflow de release | — | `main` |

- `<nome>` em kebab-case, minúsculo e curto: `ds-badge-dot`, `pre-merge`. Design system usa o prefixo `ds-`.
- `develop/<nome>` não existe (conflito de ref com `develop`): usar `epic/<nome>`.
- O `MC-DesignSystem` não tem `develop`: as branches de trabalho saem da `main` (ou da `epic/<nome>`) e o PR volta
  para ela.
- Branch mergeada é apagada automaticamente.

## Título do PR

```text
[KTK-<n>][<RELEASE>] <Tipo>: <texto>
[KTK-<n>][<RELEASE>] <Tipo> - <Área>: <texto>
```

| Parte | Regra |
| --- | --- |
| `[KTK-<n>]` | Só quando o trabalho tem card no Notion |
| `[<RELEASE>]` | Só quando o repositório tem CI de release (o `pr.yml` ou o `pre-merge.yml` passa `pr-title: true`): `MAJOR`, `MINOR`, `PATCH` ou `NONE`, e só no PR para a `main`, o único que gera versão. Num PR para `epic/*`, `develop` ou a branch de outro PR, fica de fora e não é checado. O Maria-Cacau-App não usa |
| `<Tipo>` | `Feature`, `Fix`, `Test`, `CI`, `Docs` ou `Refactor` |
| `<Área>` | Só quando diz algo que o repositório não diz, em Title Case. No App, `Design System` ajuda; no MC-DesignSystem, repete o repo e fica de fora |
| `<texto>` | No idioma de PR do repositório, curto e direto, sem ponto final: o que o PR entrega. Começa em minúscula, menos quando é um nome do código. PR que cria uma peça leva só o nome dela (`DSProgressBar`); os detalhes ficam no Overview |

Sem card e sem CI de release, fica só o padrão: `<Tipo>: <texto>`.

Exemplos: `[KTK-239][MINOR] Feature: DSProgressBar` (MC-DesignSystem, que tem CI de release), `[KTK-239] Test:
DSProgressBar` (o PR de testes dele, que vai para a branch do outro), `[KTK-148] Feature - Design System:
badge usa o DSDot` (App, com área), `[KTK-208][MINOR] Docs - Workflow: fluxo de git` (módulo com release),
`CI: pre-merge com check de evidência` (sem card).

## Idioma do PR

Título e corpo seguem o repositório: o idioma que o `AGENTS.md` dele indica, ou, sem indicação, o da
maioria dos últimos PRs mergeados. Hoje: Maria-Cacau-App, Maria-Cacau-Actions e este Docs em português;
Maria-Cacau-AI em inglês.

## Corpo do PR

O template `.github/pull_request_template.md` do repositório, preenchido; nunca um título vazio ou só o
comentário `<!-- -->` de instrução:

| Seção | Conteúdo |
| --- | --- |
| `Infos` | Tabela com o card (`KTK-<n>`), o mesmo do título, quando houver |
| `Overview` | 1 a 3 frases: o que muda e por quê |
| `Ajustes feitos` | Um item por mudança |
| `Evidências` | O link da EVD (`[EVD-<n>](<link>)`), regra em [`evidence.md`](evidence.md) |

O PR que leva um épico para a base tem regras próprias, em [`epic.md`](epic.md#pr-do-épico).

`Como testar` e `Notas para o review` são opcionais: só com conteúdo real. Sem `closes` nem coluna de
status na tabela.

## Labels

| Tipo no título | Labels |
| --- | --- |
| `Feature`, `Refactor` | `enhancement` |
| `Fix` | `bug` |
| `Test` | `tests`, o tipo do teste e `no-evidence` |
| `Docs` | `documentation` |
| `CI` | `CI-CD` |

Mais `design-system` quando a área é Design System, e `no-evidence` quando o PR não gera evidência
(regra em [`evidence.md`](evidence.md)). PR de sync leva `gitflow-sync`. Label que não existe no
repositório não é criada pela IA: avisar.

Tipo do teste:

| Label | Quando |
| --- | --- |
| `tests:automation` | Testes automatizados de tela, um por cenário aprovado |
| `tests:smoke` | O app abre e funciona no básico |
| `tests:unit` | Testes unitários |

`Test` é o PR que só mexe em teste, com no máximo o mínimo no código para o teste funcionar (um
identificador, por exemplo). Código novo com o teste junto continua `Feature` ou `Fix`, sem label de
teste. Snapshots do design system se aceitam marcando o checkbox do comentário do bot no PR; o `MC-DesignSystem` não
escuta as labels `snapshots:accept` e `snapshots:all`.

## PRs empilhados

Quando os testes novos de uma demanda (unitários, stories, referências de snapshot ou outros) tomam boa
parte do diff, a entrega vira dois PRs ligados, para a mudança real ser revisada sozinha. São dois PRs
comuns do git, um com base no outro; a funcionalidade de stacks do GitHub não é usada.

| PR | Branch | Base | Conteúdo |
| --- | --- | --- | --- |
| A, a demanda | `feature/<nome>` (ou `fix/`, `refactor/`) | A base normal: `develop`, `epic/<nome>` ou `main` | O código e só os testes existentes que precisaram mudar |
| B, os testes (tipo `Test`) | `feature/<nome>-tests`, criada a partir de `feature/<nome>` | `feature/<nome>` | Os testes novos |

- Os dois usam o mesmo card (KTK), quando houver. O corpo do B cita o A.
- **Ordem de merge:** os dois aprovados, o B entra no A (merge commit) e depois o A entra na base, com as
  regras normais. A base nunca recebe código sem os testes.
- **Snapshots aceitos no A:** quando o A aceita referências alteradas (commit do bot), a branch do A é
  mergeada no B antes do merge do B; senão o check de snapshot do B fica vermelho.
- **Draft não roda CI:** os workflows automáticos só rodam em PR pronto para review. Passar de draft para ready
  inicia a execução. Voltar para draft cancela o que está rodando, então draft e ready de novo é o jeito de parar o
  pipeline e recomeçar do zero.
- **PR só de testes sobre outro PR de testes:** `test/<nome>` pode ter como base qualquer branch de
  trabalho. A ordem de merge é a da pilha, de baixo para cima.
- Mudança pequena continua num PR só.

## Sync entre branches

PR que só puxa o que já entrou acima (`main` → `develop`, `develop` → `epic/<nome>`): o head é a própria
branch de cima, sem card, título `Sync - <head> → <base>: <o que traz>`, labels `gitflow-sync` e
`no-evidence`. Entra com merge commit (nunca squash), para as duas branches manterem o histórico comum e
o próximo sync mostrar só commits novos.

## PR de release

O `release/X.Y.Z` é aberto pelo workflow `pr-release` (disparo manual, escolhendo `major`, `minor` ou `patch`), a
partir da `develop`, e vai para a `main`:

- **Título:** `Release X.Y.Z`, posto pelo workflow (sem card, sem tipo de release: o PR é o próprio release).
- **Corpo:** nasce vazio e precisa ser preenchido com o template; o que está nele vira a nota da release publicada.
- **Evidência:** `no-evidence` ou a EVD, como em qualquer PR ([`evidence.md`](evidence.md)); o PR de release do app
  também roda a regressão no app instalado.
- **Imagens da regressão:** as novas são aceitas pelo workflow `regression-accept`, na branch de release, e o diff
  delas é revisado no PR; o push do bot derruba a aprovação do PR, que precisa ser dada de novo.
- **Merge:** squash na `main`, como a tabela de Merge. Depois, a `main` volta para a `develop` por um PR de sync.

## Merge

- Só com todos os checks verdes e a aprovação do PR.
- Depois do merge, o card é fechado pela regra do board do Kings, que vale para todos os projetos: ela fica no
  perfil do board (`KINGS_BOARD`), não aqui. O card de um PR de entrega vai para o status de entregue.

O método depende da base:

| Base | Método | Por quê |
| --- | --- | --- |
| `main` | **Squash** | Um commit por entrega, com o título do PR; a release lê o tipo nesse título |
| `develop`, `epic/<nome>` ou a branch de outro PR | Merge commit | As branches continuam abertas e precisam do histórico em comum |

A configuração do repositório vence: quando ele não aceita o método da tabela, vale o que ele aceita.
