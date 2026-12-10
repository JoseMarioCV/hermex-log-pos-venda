# Hermex Log, pós-venda e voz do cliente

Projeto de estudo que transforma o pós-venda de uma transportadora fictícia
em um processo rastreável, com atendimento padronizado, classificação
automática de feedback e leitura gerencial em quase tempo real.

A Hermex Log é uma empresa fictícia. Os dados de clientes, pedidos e
respostas de pesquisa são sintéticos, gerados para o exercício. O projeto
foi desenvolvido como entrega de um curso e serve como demonstração de
arquitetura, não como sistema em produção.

## O problema

A Hermex Log chegava ao cliente por três falhas encadeadas.

A primeira era a passagem de bastão entre vendas e pós-vendas, feita sem
handoff definido, cada pedido seguia por um caminho diferente.

A segunda era o tratamento de reclamação, sem processo, sem categoria e
sem responsável claro por etapa.

A terceira era a ausência de qualquer automação para coletar, classificar e
analisar feedback, o que deixava a liderança sem visibilidade sobre o
volume e a natureza dos problemas.

Somado a isso, o atendimento consumia tempo com dúvidas repetitivas sobre
prazo, devolução e reembolso, temas que já estavam documentados
internamente e que ninguém consultava na hora da dúvida.

## Os quatro entregáveis

| # | Entregável | Pasta | O que entrega |
| --- | --- | --- | --- |
| 1 | Assistente de prazos | `1-assistente-prazos` | Padroniza a comunicação de prazo de entrega por estado, com tabela de referência, formato fixo e regra de não prometer prazo fora da base |
| 2 | Mapeamento do processo | `2-mapeamento-processo` | Fluxograma do pós-venda, matriz RACI das nove atividades e justificativa dos pontos de automação |
| 3 | Workflow de NPS | `3-workflow-n8n` | Automação em n8n que lê a resposta da pesquisa, classifica o comentário com modelo de linguagem e notifica por e-mail |
| 4 | Dashboard e base de conhecimento | `4-dashboard-notion` | Painel de NPS e prazo no Looker Studio, base de políticas no Notion e documento de governança de dados |

## Estrutura do repositório

```text
.
├── 1-assistente-prazos/
│   ├── README.md
│   ├── planejamento.md
│   └── testes-assistente.md
├── 2-mapeamento-processo/
│   ├── README.md
│   ├── fluxograma-miro.png
│   ├── justificativa-automacao.md
│   └── matriz-raci.md
├── 3-workflow-n8n/
│   ├── README.md
│   ├── hermex-nps-automacao.json
│   ├── prompt-classificacao.md
│   └── testes.md
└── 4-dashboard-notion/
    ├── README.md
    ├── base-conhecimento.md
    ├── campos-calculados.md
    ├── dashboard-nps.png
    ├── dashboard-nps-tabela.png
    └── governanca-dados.md
