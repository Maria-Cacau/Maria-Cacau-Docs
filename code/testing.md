# Testes

> Padrão de testes unitários dos repositórios Python da Maria Cacau. Decisão:
> [`0007`](../decisions/0007-testes-pytest-qt.md). Testes de snapshot do design system (geração
> só no runner Windows) ficam na [Wiki do `MC-DesignSystem`](https://github.com/Maria-Cacau/MC-DesignSystem/wiki).

---

## Ferramenta

**pytest + pytest-qt** — exceção ao `unittest`, aceita por causa do `qtbot` (`QApplication` e
interação simulada com widgets).

## Estrutura

- `tests/` espelha o `src/`; **um arquivo por classe**, para achar o teste só pelo caminho do código.
- Classes `Test<Classe>` ou `Test<Classe><Fluxo>` quando a classe tem fluxos distintos.
- A docstring do módulo, no topo, traz o mapa de cenários.
- `# Given` / `# When` / `# Then` em todo teste — a estrutura fixa deixa claro o que é preparação,
  ação e verificação.

## Dublês e utilitários

- **Dublês** em `tests/mocks/`, públicos e sem duplicata (cada arquivo reaproveitado por quem
  precisar):
  - **Spy**: subclasse do tipo real que sobrescreve só o que precisa observar;
  - **Mock**: objeto novo, sem herdar do tipo real.
- **Utilitários** de teste em `tests/support/`.
- **Teste de contrato** (comportamento que toda implementação do contrato deve respeitar) fica no
  arquivo da classe que define o contrato, não replicado nas implementações.

## Teste que falha

Teste que falha é **bug no código**: corrige-se a aplicação, nunca se afrouxa o teste. O bug
encontrado vai na seção "Bugs found" do PR.

## Checagem de pixel

Checagem de pixel precisa ser independente da rasterização da fonte (muda entre sistemas e
versões): classificar o pixel pela **cor mais próxima** entre as esperadas, em vez de exigir cor
exata.
