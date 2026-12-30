# Conferência antes do PR

> O que passa batido na escrita e só aparece na revisão. Quem escreve confere antes de abrir o PR, e quem revisa
> procura primeiro aqui. Achado novo que serve para outros componentes entra nesta página.

---

## Estrutura

| Conferir | Regra |
| --- | --- |
| Arquivo auxiliar de um componente está em `_internal/`, mesmo sendo um só | [Pasta `_internal/`](conventions.md#pasta-_internal) |
| Peça ou mixin genérico está em `shared/`, e não dentro do componente que precisou dele primeiro | [Pasta `shared/`](conventions.md#pasta-shared) |
| Nenhum método faz várias coisas em sequência, principalmente `__init__` e `paintEvent` | [Métodos curtos](conventions.md#métodos-curtos) |
| `Args:` não repete parâmetro que já tem propriedade documentada; o `ruff` não vê isso | [Docstrings, na Wiki do DS](https://github.com/Maria-Cacau/MC-DesignSystem/wiki/Docstrings) |

Arquivo vizinho fora do padrão não serve de modelo: a regra vale mais que o exemplo antigo.

**API de um componente:**

- **O nome diz o que a coisa é, não o caso que a pediu.** `set_ctas` serve para qualquer botão da lista;
  `set_empty_action` só para a busca vazia.
- **Se pode haver mais de um, recebe uma lista**, identificada por `key`, e o signal devolve a `key`. Trocar a lista
  inteira adiciona e remove, como em `set_options` e `set_links`. Passar de um para vários depois de lançado quebra
  quem usa.
- **Chave repetida levanta `ValueError`** antes de mudar qualquer estado.

---

## Armadilhas do Qt

### Campo com lista de busca

- **`completionPrefix()` é vazio ao navegar sem digitar.** Uma linha que não é opção precisa devolver o texto do campo em
  `pathFromIndex`; com o prefixo, passar por ela com as setas apaga o campo.
- **O `QLineEdit` religa o signal do completer a cada foco**, e aí o slot dele roda depois do nosso. Não conte com a
  ordem dos slots para desfazer o que ele escreveu.
- **Dado trocado com a lista aberta** (opções, rodapé, botões) precisa atualizar a lista na hora, sem perder o texto
  digitado nem a seleção.
- **A lista cabe na tela**, contando o rodapé: quem encolhe são as linhas, que rolam.
- **`lower()` pode mudar o tamanho do texto** (`İ`). Para achar a posição de um trecho, use `re.search` com
  `re.IGNORECASE` no texto original.

### Tamanho e layout

- **Texto que quebra linha muda a altura conforme a largura.** O `sizeHint` precisa considerar a largura atual, e o
  `resizeEvent`, chamar `updateGeometry()`.
- **Layout interno guarda o tamanho antigo até o próximo ciclo de eventos.** Quem mede logo depois de alterar precisa de
  `activate()`.

### Teclado e foco

- **Tecla segurada repete:** ação de ligar e desligar ignora `isAutoRepeat()`.
- **Widget escondido continua com o foco.** Ao esconder, chame `clearFocus()`.
- **`QPlainTextEdit` só leitura deixa selecionar apenas com o mouse.** Some `TextSelectableByKeyboard`.
- **Link logo no começo de um `QLabel` prende o Shift+Tab.** Teste a volta, não só a ida.

### Pintura

- **`DSImage.sized()` devolve uma imagem nova.** Chame ao receber a imagem, nunca a cada pintura.
- **Destaque que depende de outra linha** não é repintado sozinho: o Qt só atualiza a linha que ganhou e a que perdeu a
  seleção.

---

## Testes

- **Teste de correção falha no código antigo.** Rode contra a versão sem a correção antes de subir; se passar, ele não
  prova nada.
- **Defeito de foco precisa de foco de verdade:** `clearFocus()` e `setFocus()` com a janela ativa. Um campo que já
  estava focado não recebe o evento de novo.
- **Teste também o caminho que desiste:** Esc, clicar fora, passar pelo item sem escolher. Testar só o acionamento
  esconde o que se perde no meio.
- **Imagem de hover igual à normal não testa o hover.** Compare a base nova com a do estado padrão.
- **Exceção dentro de um slot derruba o processo** no PyQt, quando não há um `sys.excepthook` próprio.
  Callback que vem de quem usa o componente entra nos casos.

---

## Antes de subir

- **Mudou só a organização de uma pintura?** Compare pixel a pixel antes e depois, com texto curto, longo, desabilitado
  e larguras diferentes. A diferença precisa ser zero.
- **Resolveu conflito?** Procure marcador esquecido (`<<<<<<<`) e rode a suíte.
- **O push depende do resultado dos testes**, nunca só vem depois deles no mesmo comando.
