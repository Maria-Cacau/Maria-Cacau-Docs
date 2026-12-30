# Maria Cacau — Docs

Fonte única das regras da Maria Cacau: arquitetura, padrões de código, decisões e fluxo de trabalho. Os outros
repositórios só apontam para cá.

Comece pelo padrão do que você vai mexer: o [app](architecture/clean-architecture/overview.md) ou o
[back](backend/overview.md).

<!-- markdownlint-disable MD013 MD033 -->

<details>
<summary>Índice</summary>

- [Arquitetura do app](#arquitetura-do-app)
- [Backend](#backend)
- [Código](#código)
- [Fluxo de trabalho, CI e decisões](#fluxo-de-trabalho-ci-e-decisões)

</details>

## Arquitetura do app

| Página | O que responde |
| --- | --- |
| [Visão geral](architecture/clean-architecture/overview.md) | Camadas, pastas e quem pode depender de quem |
| [Infraestrutura](architecture/clean-architecture/app-infrastructure.md) | Storage, bus de eventos, status bar e observabilidade |
| [Networking](architecture/networking/overview.md) | O módulo `core/network/` |

## Backend

| Página | O que responde |
| --- | --- |
| [Visão geral](backend/overview.md) | Camadas, estrutura de uma feature, erros, serviço externo e testes |
| [Features](backend/features.md) | O que cada feature tem de diferente do padrão |
| [Planilha](backend/data-source.md) | Leitura, escrita e cota |
| [Integração com o app](backend/local-integration.md) | Montagem, credenciais e troca de versão |
| [Roteamento](backend/routes-decision.md) | Por que é Flask com `test_client()` |

## Código

Vale para qualquer camada ou módulo Python.

| Página | O que responde |
| --- | --- |
| [Convenções](code/conventions.md) | Contratos, DTOs, textos de tela, signals, imports internos, métodos curtos, API que cresce e arquivo com `_` |
| [Idioma e nomes](code/language.md) | Identificadores, docstrings, comentários, enums e prefixo `DS` |
| [PyQt](code/pyqt.md) | Tamanho, pintura, teclado, foco e lista de busca |
| [Testes](code/testing.md) | pytest, estrutura, dublês e Given/When/Then |
| [Conferência antes do PR](code/checklist.md) | O que costuma passar batido: estrutura, testes e subida |

## Fluxo de trabalho, CI e decisões

| Página | O que responde |
| --- | --- |
| [Fluxo de trabalho](workflow/README.md) | Git, PR, evidência, épico, planejamento e repositório novo |
| [Como mudar este repositório](workflow/documentacao.md) | Onde cada regra mora, como escrever e como abrir o PR |
| [CI](ci/README.md) | O que cada job faz, checks vermelhos, releases e manutenção |
| [Decisões](decisions/README.md) | O que já foi decidido e por quê |

## Autor

<table>
    <tr>
        <td align="center">
            <a href="https://github.com/Gui25Reis">
                <img src="https://avatars1.githubusercontent.com/u/48360732" width="100px;" alt="Foto do Gui Reis no GitHub"/><br>
                <sub>
                    <b>Gui Reis</b>
                </sub>
            </a>
        </td>
    </tr>
</table>
