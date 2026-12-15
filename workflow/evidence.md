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
  `Evidence` na primeira execução; a coluna de relação `GitHub` também, quando o PR já está na tabela
  sincronizada do GitHub (senão só a URL é gravada); PR ↔ card pelo `[KTK-<n>]` do título.

## O que vale como evidência

- A evidência mostra o comportamento validado: imagem ou GIF do app ou do componente rodando. Tabela ou texto
  que só conta o resultado não vale, nem "conferido nos testes".
- Correção sem mudança visual também é mostrada rodando: o mesmo fluxo antes e depois, até o ponto em que a
  diferença aparece.
- A imagem é a captura como saiu, sem retoque.

## Antes e depois

Para entrega que troca telas ou componentes. O formato é o mesmo na EVD e na página do [épico](epic.md):

- Um subtítulo que abre e fecha por tela; no design system, por componente.
- Dentro dele, uma frase com o que melhora e duas colunas: **Antes** na primeira e **Depois** na segunda, cada
  uma com a versão no topo.
- Imagens separadas, uma abaixo da outra na coluna, cada uma com legenda. Nunca as duas versões na mesma imagem.

Como capturar:

- As duas versões rodando, a da base e a da branch, com a mesma janela, as mesmas datas e os mesmos dados.
- Só dados fictícios: sem a planilha real, sem o chaveiro do sistema e sem rede.
