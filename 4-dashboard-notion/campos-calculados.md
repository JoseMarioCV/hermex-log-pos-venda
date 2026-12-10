# Campos calculados no Looker Studio

Fórmulas criadas na fonte de dados pesquisa_satisfacao, mais o ajuste de
tipo de cada campo usado no painel.

## Tipos de campo ajustados

- estado, tipo geográfico, subdivisão de país nível 1
- data_pedido, data_envio e data_recebimento, tipo data
- nota_nps, tipo número

## Campos calculados

Promotores

IF(nota_nps > 8, 1, 0)

Detratores

IF(nota_nps < 7, 1, 0)

NPS

(SUM(Promotores)/COUNT(nota_nps)) - (SUM(Detratores)/COUNT(nota_nps))

Formatado como porcentagem.

Dias até envio

DATE_DIFF(data_envio, data_pedido)

Usado como métrica, média.

Dias até entrega

DATE_DIFF(data_recebimento, data_pedido)

Usado como métrica, média.

## Visualizações do dashboard

- Scorecard com NPS geral, total de promotores e total de detratores
- Mapa do Brasil colorido pelo NPS médio por estado, azul para alto e
  vermelho para baixo
- Gráfico de barras com a média de dias até entrega por estado
- Tabela com estado, quantidade de respostas, NPS, média de dias até envio
  e média de dias até entrega

## Divergência de régua registrada

O workflow considera detrator a nota menor que 6. As fórmulas do dashboard
consideram detrator a nota menor que 7 e promotor a nota maior que 8.

Um cliente com nota 6 recebe e-mail de agradecimento no fluxo automatizado
e conta como detrator no painel. A nota 6 é o único ponto onde as duas
réguas se contradizem, porque as notas 7 e 8 são neutras nas duas.

## Origem dos dados

O painel foi construído sobre a base importada do CSV, não sobre a aba de
respostas do Google Forms. Isso é intencional, para o dashboard não mudar
a cada teste do formulário, mas significa que o painel e o workflow leem
fontes diferentes hoje.
