# PyQt

> Padrões e armadilhas de código que usa PyQt, no app e no design system. O que vale para qualquer código Python está em
> [`conventions.md`](conventions.md).

---

## Tamanho e layout

**Texto que quebra linha muda a altura conforme a largura.** O `sizeHint` considera a largura atual, e o `resizeEvent`
avisa o layout de fora.

```python
@override
def sizeHint(self) -> QSize:
    hint = super().sizeHint()
    if self.width() > 0 and self.hasHeightForWidth():
        hint.setHeight(self.heightForWidth(self.width()))
    return hint

@override
def resizeEvent(self, event: QResizeEvent) -> None:
    super().resizeEvent(event)
    if event.size().width() != event.oldSize().width():
        self.updateGeometry()
```

**Layout interno guarda o tamanho antigo até o próximo ciclo de eventos.** Quem mede o widget logo depois de alterá-lo
precisa de `layout.activate()`.

---

## Pintura

**Prepare ao receber, desenhe no `paintEvent`.** Ele roda a cada movimento do mouse: carregar, reduzir ou converter ali
repete o trabalho sem parar.

```python
# evitar: `sized` devolve uma imagem nova, recarregada a cada pintura
def paintEvent(self, event):
    image = self._image.sized(16, 16)

# correto
def set_image(self, image: DSImage) -> None:
    self._image = image.sized(16, 16)
    self.update()
```

**Destaque que depende de outra linha não é repintado sozinho.** Em lista, o Qt só atualiza a linha que ganhou e a que
perdeu a seleção; o resto precisa de `viewport().update()`.

---

## Teclado e foco

- **Tecla segurada repete.** Ação de ligar e desligar ignora `event.isAutoRepeat()`.
- **Widget escondido continua com o foco.** Ao esconder, chame `clearFocus()`.
- **`QPlainTextEdit` só leitura deixa selecionar apenas com o mouse.** Some `TextSelectableByKeyboard` às flags.
- **Link logo no começo de um `QLabel` prende o Shift+Tab.** Teste a volta, não só a ida.

---

## Campo com lista de busca

**`completionPrefix()` é vazio ao navegar sem digitar.** Uma linha que não é opção devolve o texto do campo; com o
prefixo, passar por ela com as setas apaga o que estava escrito.

```python
@override
def pathFromIndex(self, index: QModelIndex) -> str:
    if index.data(ROW_ROLE) is None:
        return self._typed()  # e não self.completionPrefix()
    return index.data(Qt.ItemDataRole.DisplayRole) or ""
```

- **O `QLineEdit` religa o signal do completer a cada foco**, e aí o slot dele roda depois do nosso. Não conte com a
  ordem dos slots para desfazer o que ele escreveu.
- **Dado trocado com a lista aberta** atualiza a lista na hora, sem perder o texto digitado nem a seleção.
- **A lista cabe na tela**, contando o rodapé: quem encolhe são as linhas, que rolam.

---

## Exceção dentro de um slot

**Derruba o processo**, quando não há um `sys.excepthook` próprio. Callback que vem de quem usa o componente entra nos
testes.
