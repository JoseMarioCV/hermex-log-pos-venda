# Hermex Log, automação do pós-venda e voz do cliente

Projeto de estudo que automatiza coleta, classificação e análise de feedbacks
de clientes de uma transportadora fictícia, com assistente de autoatendimento.

## O problema
Vendas passa o cliente para o pós-vendas sem handoff definido. Reclamação chega
por formulário e ninguém classifica. Dúvida sobre devolução e reembolso já está
documentada, mas o atendente não acha na hora.

## Objetivo
Transformar o pós-venda em processo rastreável, com autoatendimento para dúvidas
repetitivas, classificação automática de feedback e leitura gerencial.

## Entregáveis

 1 
|
 Assistente de autoatendimento 
|
 concluído 
|
 docs/03 
|
|
 2 
|
 Mapeamento do processo 
|
 concluído 
|
 docs/02 
|
|
 3 
|
 Workflow n8n 
|
 concluído (escopo reduzido) 
|
 workflow/ + docs/04 
|
|
 4 
|
 Dashboard Looker Studio 
|
 concluído 
|
 assets/ + docs/05 
|

## Arquitetura
![fluxo](assets/arquitetura.png)
Google Forms -> Google Sheets -> n8n -> classificação por LLM ->
notificação Gmail + dashboard Looker Studio

## Stack
Google Forms, Google Sheets, n8n, API de LLM, Looker Studio, Notion

## Como funciona o workflow
1. Resposta nova entra na planilha
2. Gatilho no n8n dispara
3. Condicional por nota NPS
4. LLM classifica em Atraso, Defeito, Embalagem, Atendimento ou Outro
5. Detrator recebe tratamento do pós-vendas, não detrator recebe agradecimento

## Decisões de projeto
- Por que semântico alimenta o assistente e dado bruto alimenta o dashboard
- Por que o assistente não concede reembolso nem promete prazo
- Por que a classificação não tem aprovação manual, só a ação crítica tem

## Limitações conhecidas
- Coleta só via Google Forms, multicanal não implementado
- Roteamento só por categoria, sem urgência
- Base do Notion em rascunho, sem validação do time de pós-vendas
- Dashboard exige login Google, verificação externa limitada
- Três das seis métricas pedidas não têm fonte na base atual

## Próximos passos
Ver docs/07-pendencias-e-proximos-passos.md

## Autor
Zé Mário
