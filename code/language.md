# Idioma e Estilo de Código

> Regras de escrita aplicadas a todo repositório Python da Maria Cacau. Convenções de estrutura
> (imports, contratos, DTOs) ficam em [`conventions.md`](conventions.md).

---

## Idioma

| O quê | Idioma | Por quê |
| --- | --- | --- |
| Identificadores: classes, funções, variáveis, arquivos | Inglês | Convenção da linguagem e das bibliotecas; nome misto (`calcular_total` ao lado de `get_items`) quebra a leitura |
| Docstrings, comentários e mensagens de script | pt-BR | O time lê em português; a explicação do porquê pesa mais que o termo |
| Commits | Inglês | Histórico legível por ferramentas e por quem vem de fora |
| PRs | pt-BR | Revisados pelo time |

Nos módulos (ex.: `MC-DesignSystem`), o `ruff` com a regra `D` e `convention = "google"` exige docstring em todo
item público e valida o formato — a ferramenta barra o que faltar. No app, o `ruff.toml` não liga a `D`: a
docstring é conferida na revisão. Seções
`Args:`/`Returns:`/`Raises:` mantêm as palavras-chave em inglês: são as que IDE e geradores de
documentação reconhecem; o conteúdo segue em pt-BR.

Forma das docstrings (resumo de uma linha, discussão curta, exemplo só nos tipos principais):
[`0008`](../decisions/0008-docstrings-pt-br.md).

## Comentário só quando o porquê não é óbvio

O código diz **o quê**; o comentário existe para o **porquê** que o código não mostra (restrição
externa, armadilha, escolha contra o caminho óbvio). Comentário que narra o que a linha já diz
envelhece e mente na primeira refatoração. Nunca narra a sessão de trabalho, nem cita card, item
de lista ou documento interno — ver a seção abaixo.

## Docstrings e Comentários: independentes de contexto

**Uma docstring vale pelo que explica pra quem abre o arquivo sem ter lido nada além dele.** Não
citar a demanda, a conversa, uma data de decisão, ou um módulo de outro repositório que o leitor
não tem como abrir. O teste: se a referência desaparecesse (um repo externo que saiu do ar, uma
sessão de meses atrás), a docstring ainda precisa explicar o "porquê" sozinha.

```python
# evitar — depende de um repo externo que o leitor não tem acesso, e não explica nada por si só
"""`resolve()` não toca em keychain nem em disco — por isso é testável sozinha, mesma ideia do
`KeychainProvider` injetável do módulo que originou este desenho (`KingsStorage`)."""

# correto — o mesmo porquê, sem depender de nada fora deste arquivo
"""`resolve()` não toca em keychain nem em disco — por isso é testável sozinha, sem precisar
simular I/O ou mockar o sistema operacional."""
```

```python
# evitar — é história de commit, não explica a divisão de responsabilidade atual
"""Backend puro: só conhece o arquivo. Era o `SecurityStorage` antes de o resolver existir."""

# correto — diz por que este arquivo existe separado, hoje
"""Backend puro: só conhece o arquivo, sem lógica de decisão — quem escolhe usar este backend
ou o `KeychainStorage` é o `SecurityStorage`."""
```

**Isso não proíbe apontar para outro arquivo do próprio repositório** — `# mesmo precedente do
threading.Lock() em GoogleSheetsDataSource` é válido, porque quem ler pode abrir esse arquivo e
verificar. O que não vale é apontar para algo que só existia na cabeça de quem escreveu, ou numa
conversa/documento que o código em si não referencia de forma rastreável.

**Data e nome de demanda são para a documentação de demandas do projeto**, não para o comentário. Uma decisão fechada
numa data vira, no código, só o
porquê técnico — a data e o "por que discutimos isso" ficam registrados lá, com o histórico da
demanda; o comentário não precisa (e não deve) linkar de volta pra isso.

---

## Conjunto fechado vira enum, não string

Quando os valores possíveis são um conjunto conhecido (estados, papéis, tipos de evento), o tipo é
um `Enum`. String solta deixa o typo passar em silêncio até a execução; o enum falha no import,
completa no editor e permite o checker de exaustividade.

## Variável nomeada pelo propósito, não pela tecnologia

`session_token`, não `keychain_value`; `orders`, não `sheet_rows`. O nome pela tecnologia vaza o
detalhe de implementação para quem consome e obriga a renomear tudo no dia em que a fonte trocar
(planilha por banco, keychain por arquivo).

## Componentes customizáveis por parâmetros explícitos

A customização de um componente entra como parâmetro nomeado do construtor — nada de `**kwargs`
genérico ou dicionário de opções. O que precisa mudar depois de criado ganha propriedade com setter
ou método `set_…` explícito. Parâmetro explícito aparece na assinatura, na docstring e no
autocompletar, e a verificação de tipos o cobre.

## Prefixo `DS` no design system

Todo tipo do design system leva o prefixo `DS` — classes, enums, Protocols, mixins, públicos e
privados (`_DS…`). O prefixo evita colisão com nomes do Qt e do app e deixa claro de onde vem o
tipo em qualquer import. As regras que valem só para o DS (tokens, paleta, imagens, ícones) estão
na [Wiki do `MC-DesignSystem`](https://github.com/Maria-Cacau/MC-DesignSystem/wiki).
