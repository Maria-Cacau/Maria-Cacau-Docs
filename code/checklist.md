# Conferência antes do PR

> O que passa batido na escrita e só aparece na revisão. Quem escreve confere antes de abrir o PR, e quem revisa
> procura primeiro aqui. Achado novo vira regra na página do assunto; aqui entra só o que conferir.

---

## Estrutura

| Conferir | Regra |
| --- | --- |
| Arquivo auxiliar de um componente está em `_internal/`, mesmo sendo um só | [Pasta `_internal/`](conventions.md#pasta-_internal) |
| Peça ou mixin genérico está em `shared/`, e não dentro do componente que precisou dele primeiro | [Pasta `shared/`](conventions.md#pasta-shared) |
| Nenhum método faz várias coisas em sequência, principalmente `__init__` e `paintEvent` | [Métodos curtos](conventions.md#métodos-curtos) |
| O nome de uma API diz o que a coisa é, e o que pode ser mais de um já nasce lista | [API que cresce](conventions.md#api-que-cresce) |
| Tudo o que pode falhar roda antes de mudar o estado | [Validar antes de alterar](conventions.md#validar-antes-de-alterar) |
| Tela em PyQt: tamanho, foco, teclado, pintura e lista de busca | [PyQt](pyqt.md) |
| `Args:` não repete parâmetro que já tem propriedade documentada; o `ruff` não vê isso | [Docstrings, na Wiki do DS](https://github.com/Maria-Cacau/MC-DesignSystem/wiki/Docstrings) |

Arquivo vizinho fora do padrão não serve de modelo: a regra vale mais que o exemplo antigo.

---

## Testes

- **Teste de correção falha no código antigo.** Rode contra a versão sem a correção antes de subir; se passar, ele não
  prova nada.
- **Defeito de foco precisa de foco de verdade:** `clearFocus()` e `setFocus()` com a janela ativa. Um campo que já
  estava focado não recebe o evento de novo.
- **Teste também o caminho que desiste:** Esc, clicar fora, passar pelo item sem escolher. Testar só o acionamento
  esconde o que se perde no meio.
- **Imagem de hover igual à normal não testa o hover.** Compare a base nova com a do estado padrão.

---

## Antes de subir

- **Mudou só a organização de uma pintura?** Compare pixel a pixel antes e depois, com texto curto, longo, desabilitado
  e larguras diferentes. A diferença precisa ser zero.
- **Resolveu conflito?** Procure marcador esquecido (`<<<<<<<`) e rode a suíte.
- **O push depende do resultado dos testes**, nunca só vem depois deles no mesmo comando.
