# Épico

Como descrever um épico no Notion e o PR que leva a branch `epic/<nome>` para a base. Quem abre a página
precisa entender o que a entrega muda sem ler os cards nem o código.

## Níveis

| Nível | Onde | O que é |
| --- | --- | --- |
| Épico (`FT-<n>`) | Base **[Kings] Features** | A entrega inteira: uma versão nova, uma frente grande |
| Card (`KTK-<n>`) | Base **[Kings] Tasks** | Uma parte da entrega, ligada ao épico pela coluna `Feature` |

- A entrega que junta vários cards é um épico, nunca mais um card solto.
- Todo card da entrega fica ligado ao épico. Card que já pertence a outro épico continua nele e é citado nas
  etapas.

## Página do épico

Template **Épico**, com o ícone da Maria Cacau. A coluna `Descrição` leva uma frase. Seção que não se aplica
sai; nenhuma fica com o texto de instrução.

| Seção | Conteúdo |
| --- | --- |
| O problema | Uma situação concreta que mostra por que o estado atual não serve |
| Pronto quando | Uma frase que dá para conferir |
| O que muda | Se as funções são novas ou as mesmas, e uma tabela com o assunto, como é na versão atual e como fica |
| Antes e depois | Um subtítulo por tela, no formato de [`evidence.md`](evidence.md#antes-e-depois) |
| O que saiu | O que existia e deixa de existir, mesmo sem uso |
| Etapas | Tabela com a etapa, os cards, o que ela entrega com os PRs, e de qual etapa depende |
| Contexto técnico | Tabela com a parte, hoje e depois |
| Escopo | Em checkbox: o que quem usa passa a conseguir fazer |
| Fora do escopo | O que fica para outra entrega, com o link quando ela existe |
| Decisões | Tabela com a decisão, o porquê e a data |
| Riscos | Tabela com o risco e a saída |
| Ao fechar | Regras levadas para a página da feature; `Entrega` preenchida em todos os cards |

**O que muda**, **Antes e depois** e **O que saiu** são o centro da página: dizem o que a entrega traz.
Épico sem tela, como o de testes, troca o antes e depois por uma explicação do que é e de como deve ser.

O épico só fecha com a confirmação do dono do projeto, mesmo com todos os cards concluídos.

## PR do épico

Segue as regras de [`git.md`](git.md), com estas diferenças:

- **Título:** o card da etapa que leva a branch para a base (ex.: `[KTK-245]`).
- **Infos:** uma linha para o épico e outra para o card.
- **Ajustes feitos:** um tópico por área e, dentro dele, um subtópico por PR:

  ```markdown
  - **Produtos e Entregas:** telas novas, abas, gráficos e ações iguais nas duas
    - #136: tela Produtos no DS v6
    - #141: abas Por Dia e Por Pedido em Produtos
  ```

- **Evidências:** a EVD do antes e depois primeiro, depois as EVDs dos PRs que entraram na branch.
- **Notas para o review:** o que falta para mergear e o que fica para depois.
- **Versões oficiais:** a base não recebe dependência em versão de desenvolvimento. O PR fica aberto, com o
  motivo nas notas e o card bloqueado, até a versão oficial sair.
- **Checks que não rodam:** no Maria-Cacau-App, um robô pode deixar no topo da épica um commit com
  `[skip ci]`, e o GitHub pula os checks do PR. Um commit novo na branch, por PR, faz eles rodarem.

## Exemplo

A versão 6 do app:

- Épico: [FT-20](https://app.notion.com/p/App-v6-Nova-vers-o-do-aplicativo-4358775d8565810e8ad4cf0c4d31076e)
- Evidência: [EVD-80](https://app.notion.com/p/App-v6-Antes-e-depois-das-telas-4358775d8565816587b0d7f67be667cc)
- PR: [Maria-Cacau-App#179](https://github.com/Maria-Cacau/Maria-Cacau-App/pull/179)
