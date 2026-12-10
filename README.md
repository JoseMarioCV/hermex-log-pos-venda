# Hermex Log, automação de pós-venda e NPS

Projeto de estudo fictício, desenvolvido como entregável do Checkpoint da Alura.
A Hermex Log não é uma empresa real e todos os dados são simulados.

Automação de ponta a ponta do pós-venda de uma transportadora: padronização da
comunicação de prazos, mapeamento do processo, workflow de NPS no n8n com
classificação por IA e dashboard gerencial no Looker Studio.

## As quatro etapas

|
 Etapa 
|
 O que foi feito 
|
 Evidência 
|
|
---
|
---
|
---
|
|
 1 
|
 GPT "Hermex Prazos" para padronizar prazo de entrega por estado 
|
`1-assistente-prazos/`
|
|
 2 
|
 Fluxograma no Miro, matriz RACI e critérios de automação 
|
`2-mapeamento-processo/`
|
|
 3 
|
 Workflow n8n de NPS com classificação por Gemini e notificação por Gmail 
|
`3-workflow-n8n/`
|
|
 4 
|
 Dashboard de NPS por região no Looker Studio e base no Notion 
|
`4-dashboard-notion/`
|

## Fluxo da automação

Google Forms → Google Sheets → n8n → condicional por nota NPS →
classificação por Gemini (Atraso, Defeito, Atendimento, Embalagem, Outro) →
e-mail para o pós-vendas (detrator) ou agradecimento ao cliente

## Stack

ChatGPT (GPTs customizados), Miro, Google Sheets, Google Forms, n8n, Gemini,
Gmail, Looker Studio, Notion

## Observações e limites identificados

- O corte de NPS difere entre etapa e dashboard, detalhado em `3-workflow-n8n/README.md`
- Dashboard construído sobre a base importada do CSV, não sobre a aba do Forms
- Dados, nomes e e-mails são fictícios

## Autor

Zé Mário, em transição de carreira para dados, IA e automação.
