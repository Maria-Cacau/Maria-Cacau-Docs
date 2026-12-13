# Evidência de PR

- **EVD** é a página de evidência de um PR na base **[Kings] Evidências** do Notion.
- **KTK** é o prefixo do card do Notion (`KTK-<n>`) que origina o trabalho.
- Todo PR de código tem uma EVD **aprovada**, ligada ao card (KTK) e ao PR; o link dela vai na
  seção **Evidências** do PR.
- O check `pre-merge` espera a EVD aprovada.
- PR só de docs, CI ou testes leva a label `no-evidence` e dispensa a EVD.
