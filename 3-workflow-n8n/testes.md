# Registro de testes

O workflow foi testado com dez respostas fixadas no n8n, do pedido P081
ao P090, cobrindo notas de 1 a 10.

## Casos de entrada usados no teste

- P081, nota 10, comentário: chegou antes do prazo, tudo em perfeito
  estado, atendimento nota dez.
- P082, nota 9, comentário: entrega rápida, mas o rastreio demorou a
  atualizar no primeiro dia.
- P083, nota 1, comentário: pedido atrasou 12 dias e ninguém avisou,
  cliente precisou ligar três vezes.
- P084, nota 7, comentário: chegou no prazo, nada de mais.
- P085, nota 2, comentário: produto chegou quebrado dentro da caixa,
  cliente quer reembolso.
- P086, nota 8, comentário: bom atendimento ao remarcar a entrega.
- P087, nota 5, comentário: caixa chegou amassada, mas o produto estava
  inteiro.
- P088, nota 10, comentário: superou a expectativa, entrega impecável.
- P089, nota 3, comentário: produto extraviado, refizeram a entrega 18
  dias depois sem explicação.
- P090, nota 4, comentário: veio produto diferente do pedido e sem nota
  fiscal.

## Cenários exigidos pelo enunciado

- Detrator, nota menor que 6, deve percorrer classificação por IA e
  gerar e-mail de reclamação ao pós-vendas. Casos usados: P083, P085,
  P087, P089 e P090.
- Promotor, nota maior ou igual a 9, deve gerar e-mail de agradecimento
  ao cliente. Casos usados: P081, P082 e P088.

## Resultado observado

Verificação feita na caixa de e-mail em 10/12/2026, sem depender do
histórico de execuções do n8n.

- Cenário detrator, nota menor que 6: os e-mails de reclamação chegaram ao
  endereço de destino, com nome, pedido, nota, categoria e comentário
  original no corpo.
- Cenário promotor, nota maior ou igual a 9: os e-mails de agradecimento
  saíram corretamente para o cliente, mencionando nome e pedido.
- Categoria devolvida pela IA por caso: não registrada nesta verificação,
  que olhou apenas a chegada dos e-mails.

## Ponto de atenção identificado no teste

Os casos P084 com nota 7 e P081 com nota 10 mostram que o corte atual
trata nota 6 e acima como não detrator. Na régua de NPS usada no
dashboard, detrator é nota menor que 7, e promotor é nota maior que 8.
Ou seja, a nota 6 entra no fluxo de agradecimento e conta como detrator
no painel. Inconsistência registrada, não corrigida.
