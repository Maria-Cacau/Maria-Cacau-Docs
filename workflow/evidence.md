# Evidência de PR

- **EVD** é a página de evidência de um PR na base **[Kings] Evidências** do Notion.
- **KTK** é o prefixo do card do Notion (`KTK-<n>`) que origina o trabalho.
- Todo PR de código tem uma EVD **aprovada**, ligada ao card (KTK) e ao PR; o link dela vai na
  seção **Evidências** do PR.
- O check `pre-merge` espera a EVD aprovada.
- A label `no-evidence` dispensa a EVD quando o PR não gera evidência própria: não há nada novo para
  mostrar, ou a própria CI já é a prova. Exemplos: PR de CI ou de docs, e demandas do design system em
  que o snapshot da CI já mostra que está tudo certo.
