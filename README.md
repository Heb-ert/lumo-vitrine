# Lumo

Painel de indicadores comerciais que criei para a Natural Gurt, indústria de laticínios. Este repositório é a vitrine do projeto; o código do sistema é privado.

> **Todos os dados são fictícios.** Pessoas, clientes, cidades, pedidos e valores foram gerados para a demonstração.

[![Abrir demonstração](img/abrir.svg)](https://heb-ert.github.io/lumo-vitrine/)

[![Tela Faturamento do Lumo, com meta, projeção, evolução mensal e mix por família](img/faturamento.png)](https://heb-ert.github.io/lumo-vitrine/)

## O que o painel responde

- **Meta e ritmo:** quanto foi vendido, quanto falta e quanto é preciso vender por dia útil para chegar à meta.
- **Clientes:** quem comprou, quem parou de comprar e o histórico de cada um.
- **Troca, retorno e bonificação:** quanto pesam sobre o faturado e por quais motivos.
- **Mix por família:** o que cada equipe vende mais ou menos que a média.
- **Acesso por perfil:** direção, gerente, supervisor e vendedor veem cada um a sua parte.

## Telas do sistema

São capturas do sistema real, rodando com o banco de demonstração.

| Início | Clientes | Troca |
| :-: | :-: | :-: |
| ![Tela Início](img/inicio.png) | ![Tela Clientes](img/clientes.png) | ![Tela Troca](img/trocas.png) |

## Demonstração navegável

O arquivo [`index.html`](index.html) é uma versão reduzida do painel, com o visual do sistema, filtros por mês e gerente e os temas Grafite e Manhã. Abra em [heb-ert.github.io/lumo-vitrine](https://heb-ert.github.io/lumo-vitrine/) ou baixe o arquivo: ele também funciona sem internet.

## Tecnologias

- **Sistema:** Python, Django, PostgreSQL, Docker, HTML, CSS e JavaScript.
- **Demonstração:** um único arquivo HTML, sem bibliotecas.

## Autoria

Criado por [Hebert Souza Santos](https://www.linkedin.com/in/hebertsouzasantos). Fonte Plus Jakarta Sans, sob a [SIL Open Font License](LICENCA-FONTE.txt).
