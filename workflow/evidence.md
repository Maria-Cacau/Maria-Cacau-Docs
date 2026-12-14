# Evidência de PR

- **EVD** é a página de evidência de um PR na base **[Kings] Evidências** do Notion.
- **KTK** é o prefixo do card do Notion (`KTK-<n>`) que origina o trabalho.
- Todo PR de código tem uma EVD **aprovada**, ligada ao card (KTK) e ao PR; o link dela vai na
  seção **Evidências** do PR.
- O job `Evidence` do PR espera a EVD aprovada (nos repositórios ainda não migrados, o check `pre-merge`).
- A label `no-evidence` dispensa a EVD quando o PR não gera evidência própria: não há nada novo para
  mostrar, ou a própria CI já é a prova. Exemplos: PR de CI ou de docs, e demandas do design system em
  que o snapshot da CI já mostra que está tudo certo.
- A evidência é produzida para o revisor, não por ele: a IA confere cada imagem e publica a EVD direto, sem
  prévia. O PR e a EVD são revisados separadamente; aprovar a EVD no Notion deixa o check verde em segundos.
- Ligações: PR → EVD pelo link em **Evidências**; EVD → PR, coluna `PR` (URL), preenchida pelo próprio
  `Evidence` na primeira execução; coluna de relação `GitHub` só à mão (a API não grava); PR ↔ card pelo
  `[KTK-<n>]` do título.
