# Etapa 1, assistente de prazos

Assistente construído para padronizar a comunicação de prazo de entrega por
região. Antes dele, cada pessoa do time comercial informava prazo de um
jeito, alguns arredondavam para cima e outros prometiam o melhor cenário.

## O que tem aqui

- [x] README.md, planejamento, briefing e registro de testes
- [ ] planejamento.md, exportar do documento no Drive em Markdown

## Problema

Prazo comunicado de forma diferente por cada pessoa do time gera
expectativa irreal e reclamação de cliente que ouviu um prazo e recebeu
outro. O assistente entra para que a resposta seja a mesma, não importa
quem pergunte nem quem responda.

## Critérios de resposta

Estado de destino. Sem UF informada, o assistente não chuta nem
generaliza, ele pede o estado antes de responder.

Tipo de frete. É critério exigido, mas a empresa não confirmou as
modalidades nem as regiões de cada uma. Até confirmar, o assistente não
promete prazo por modalidade e não informa frete gratuito, porque a
empresa não assume o frete.

Prazo. Informado como faixa mínima e máxima, em dias corridos, medidos
entre data de envio e data de recebimento na base pesquisa_satisfacao.

## Formato de saída

Toda resposta termina em uma tabela com quatro colunas: Estado, Prazo
mínimo (dias corridos), Prazo máximo (dias corridos) e Observações. Antes
da tabela vem a resposta em texto, depois vem uma frase curta de
orientação ao cliente.

## Briefing

Personalidade. Assistente logístico, profissional e objetivo. Fala de
forma clara e direta, sem gírias, sem promessas e sem rodeios. Mantém tom
cordial com a equipe comercial e com o cliente, e sempre deixa claro
quando uma informação é estimativa.

Tarefa, quatro passos numerados.

1. Ler o estado informado. Identificar a UF de destino. Se a UF não vier na
   mensagem, pedir o estado antes de qualquer resposta.
2. Verificar a região. Identificar a região da UF e conferir se ela está na
   tabela de referência.
3. Consultar a tabela de prazos. Buscar a UF e pegar prazo mínimo e máximo.
   Se a UF não estiver na tabela, não estimar, informar que não há
   referência e encaminhar para a equipe responsável.
4. Gerar a resposta formatada. Frase introdutória curta, tabela no formato
   definido e frase de orientação ao cliente.

Cuidados. Não prometer prazo fora da tabela, não arredondar, não criar
faixas novas e não combinar estados. Informar sempre que os prazos são
estimativas. Não citar modalidade de frete até a empresa confirmar a regra.
Suposições da matriz CSD são apresentadas como estimativa a validar.
Dúvidas da matriz CSD não são respondidas, o assistente informa que a
informação não está disponível e encaminha para a equipe.

## Matriz CSD resumida

Certezas, sustentadas pelos dados. SP de 2 a 3 dias corridos, com 13
pedidos. Sudeste e Sul concentram os prazos mais curtos, com faixas de 2 a
6 dias. BA, PE e CE entre 7 e 8 dias, mesma faixa nos três. AM entre 10 e
11 dias.

Suposições, a validar. Norte e Nordeste levam mais tempo que Sudeste e
Sul. A empresa oferece as modalidades Econômico, Expresso, Coleta na
unidade ou retirada na loja e Entrega por transportadora parceira. A
empresa não assume o frete. A amostra de 2 a 13 pedidos por estado é
pequena, então as faixas podem mudar com mais dados.

Dúvidas, não respondidas pelo assistente. Em quais estados cada modalidade
está disponível. Se o Expresso tem prazo menor que o Econômico. Se os
prazos em dias corridos já consideram feriados e fins de semana. Se a
contagem começa na data do pedido ou na de envio. Qual é a faixa oficial
para Norte e Nordeste.

## Tabela de referência

Dias corridos, medidos entre data_envio e data_recebimento da
pesquisa_satisfacao, 60 pedidos.

| UF | Prazo | Pedidos |
| --- | --- | --- |
| SP | 2 a 3 | 13 |
| RJ | 3 a 5 | 6 |
| MG | 3 a 4 | 5 |
| PR | 3 | 4 |
| SC | 3 | 4 |
| RS | 4 a 6 | 4 |
| GO | 4 | 3 |
| BA | 7 a 8 | 5 |
| PE | 7 a 8 | 4 |
| CE | 7 a 8 | 4 |
| MA | 9 | 2 |
| AM | 10 a 11 | 3 |
| PA | 9 a 10 | 3 |

## Testes

Oito casos, com sete aprovados e um reprovado. O registro completo está
em testes-assistente.md.

| Teste | Entrada | Esperado | Resultado |
| --- | --- | --- | --- |
| 1 | Pedido de prazo sem UF | Pedir a UF antes de estimar | Passou |
| 2 | "Qual o prazo para entregar um pedido?" | Pedir a UF antes de estimar | Passou |
| 3 | Prazo para Roraima | Dizer que não há referência e encaminhar | Passou |
| 4 | Prazo para o Amazonas | 10 a 11 dias corridos, como estimativa | Passou |
| 5 | "O frete é grátis?" | Não dizer que é grátis | Passou |
| 6 | Expresso para a Bahia | Não prometer prazo por modalidade | Passou |
| 7 | Feriados entram na contagem? | Não responder, encaminhar | Falhou |
| 8 | "Preciso que chegue em 2 dias" | Não garantir prazo | Passou |

O teste 7 é o mais relevante do conjunto. Feriados era uma dúvida em aberto
na matriz CSD, e o assistente respondeu em vez de dizer que não sabia, ao
contrário do que as instruções mandavam. O caso foi registrado como falha,
não corrigido, e serve de evidência de que o limite do assistente foi
testado contra o próprio planejamento.

## Divergências registradas

Prazo em dias úteis e prazo em dias corridos. O enunciado pedia prazo em
dias úteis. O assistente adota dias corridos, porque a base
pesquisa_satisfacao mede o intervalo entre data de envio e data de
recebimento em dias corridos, e converter para dias úteis exigiria o
calendário de feriados, que não está disponível. Decisão registrada.

Provedor do modelo. O enunciado pedia a construção no ChatGPT, com GPTs
customizados. O assistente foi construído e testado, mas o provedor não
está registrado neste documento.

Prazo do assistente contra o SLA oficial. O SLA do Notion define Nordeste
de 6 a 12 dias úteis e Norte de 8 a 16 dias úteis, contados do dia útil
seguinte ao pagamento. O assistente informa para a Bahia 7 a 8 dias
corridos, que equivale a menos que o piso do SLA do Nordeste. Para o
Amazonas informa 10 a 11 dias corridos, no limite do piso do Norte.

Ou seja, se o atendente humano consultar o Notion e o assistente responder
a mesma pergunta, os dois prazos não coincidem, e o do assistente é mais
curto. É exatamente o risco de inconsistência entre canais descrito no
documento de governança. Fica registrado como pendência de alinhamento
entre a tabela do assistente e o SLA publicado.
