# Planejamento de entregas

Como um plano aprovado vira etapas e cards na Maria Cacau. As etapas são as do fluxo base do agente TPO
(skill `tpo` do plugin `kings-workspace`); esta página diz quem resolve cada uma aqui e o que um card
precisa ter.

## Quem resolve cada etapa

| Etapa | Quem resolve | Sai com |
| --- | --- | --- |
| Investigação / POC | Sessão do assunto, com relatório em `reports/` | Decisão do Gui: seguir ou parar |
| Infra/CI | Sessão de Actions (KingsActions + Maria-Cacau-Actions) | Release das actions |
| Protótipo | Open Design (protótipo navegável + moodboard), card de prototipação | Protótipo aprovado e gaps do DS mapeados |
| Design System | Sessão do DS (`epic/ds-v2`) | Release dev do `mc-designsystem` |
| Cenários de teste | Analista que não vê o código; Gui aprova | Cenários MCBDD no card |
| Implementação | Sessão do app (worktree por branch) | PR com identifiers e EVD |
| Testes | Sessão de automation, PR separado do da feature | PR de testes |
| Entrega | Sessão do app | Release, cards concluídos, feature fechada |

## Ordem e paralelos

- Assets antes do DS, DS antes do app: o app nunca acessa o interno de um widget do DS; se precisa, vira
  card de DS.
- Gaps do DS são mapeados no protótipo, nunca descobertos na implementação.
- Testes andam em paralelo à implementação assim que os identifiers existem; defeito conhecido vira `xfail`.
- Sync entre épicas entra como etapa quando uma tela vive em outra épica.

## Card pronto

- Dor em uma frase; escopo e o que não entra
- Protótipo aprovado com imagem de cada quadro
- Todos os estados: vazio, carregando, resultado, erro, confirmação destrutiva; textos exatos
- Dados e onde moram (storage, planilha); restrições (não escrever na planilha, mascarar dados pessoais)
- Componentes do DS usados e gaps já resolvidos; API do DS decidida (assinatura, defaults, enum ou valor)
- Cenários MCBDD em checkbox, com resultado observável
- Dependências com o número do card; o que bloqueia outra etapa marcado
- Repositório, branch base e se gera release dev
- Tipo certo: investigação é Spike; um card único para um lote de fixes
