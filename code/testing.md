# Testes

> Padrão de testes dos repositórios Python da Maria Cacau (unitários, de tela e de fumaça). Decisão:
> [`0007`](../decisions/0007-testes-pytest-qt.md). Testes de snapshot do design system (geração
> só no runner Windows) ficam na [Wiki do `MC-DesignSystem`](https://github.com/Maria-Cacau/MC-DesignSystem/wiki).

---

## Ferramenta

**pytest + pytest-qt** — exceção ao `unittest`, aceita por causa do `qtbot` (`QApplication` e
interação simulada com widgets).

## Estrutura

- `tests/unit/` espelha o pacote do código (`maria_cacau/core/x.py` → `tests/unit/core/test_x.py`); **um arquivo por
  classe**, para achar o teste só pelo caminho do código. Teste de fluxo, que cruza várias classes, é a exceção e
  leva o nome do fluxo.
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

## Pastas de `tests/` do app

| Pasta | O que tem |
| --- | --- |
| `unit/` | Testes unitários, pelo padrão acima |
| `automation/` | Testes de tela: uma pasta por tela (`products/`, `deliveries/`, `meta/`, `settings/`, `updates/`, `opening/`), um teste por cenário aprovado |
| `smoke/` | O app inteiro no ambiente de teste (`MC_ENVIRONMENT=test`), pelo clique: abre autenticado e consulta produtos |
| `mocks/` | Dublês compartilhados |
| `support/` | Fixtures e utilitários: janela principal, guardas de rede e de diálogo, telas, navegação pela sidebar, área de transferência |
| `regression/` | O motor e os cenários da regressão da release; roda no workflow `regression`, fora da suíte rápida |

Regras dos testes de tela (`automation/`):

- Cada teste leva `@pytest.mark.scenario("MCBDD-n")`; o `conftest.py` aborta a coleta se faltar o marcador ou se um
  id se repetir.
- Cenário que falha por defeito conhecido leva `xfail(strict=True)` com o motivo, sem citar card; o `xfail` sai
  quando o defeito é corrigido.
- Diálogo esperado: `with expected_dialog() as dialog:` exige exatamente um diálogo no bloco e expõe `title` e
  `message`; diálogo fora do bloco reprova o teste.
- Falha da planilha: `sheet_fault(exceção)` faz a próxima leitura da planilha falsa levantar a exceção do cliente
  real (ex.: `requests.exceptions.ConnectionError` vira DS06), com o tratamento de erro do app rodando de verdade;
  vem desligada e é zerada ao fim de cada teste.
- As telas de relatório (consultar, limpar, copiar, salvar) partilham a base `ReportScreen`, em `tests/support/`.

Cobertura: o pipeline do app reprova PR com menos de 80 % de cobertura no código novo ou no total.

## Teste que falha

Teste que falha é **bug no código**: corrige-se a aplicação, nunca se afrouxa o teste. O bug
encontrado vai na seção "Bugs found" do PR.

## Checagem de pixel

Checagem de pixel precisa ser independente da rasterização da fonte (muda entre sistemas e
versões): classificar o pixel pela **cor mais próxima** entre as esperadas, em vez de exigir cor
exata.
