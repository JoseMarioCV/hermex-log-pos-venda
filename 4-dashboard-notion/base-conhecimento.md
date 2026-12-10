# Base de conhecimento no Notion

Database Processos Hermex Log, com três páginas em versão 1.0, todas com
status Validado e última revisão em 10/12/2026.

Link do database: https://app.notion.com/p/432ef7a164a581d69b85ce2ceac34e8e

Propriedades do database: Nome (título), Categoria (seleção), Status
(seleção), Dono (texto), Versão (texto), Última revisão (data).

## Política de Devolução

Categoria Política, dono Pós-vendas, versão 1.0, status Validado.

Link: https://app.notion.com/p/Pol-tica-de-Devolu-o-432ef7a164a58187a52ad436a47ff101

Prazo de devolução de 7 dias corridos a partir do recebimento do produto.

Condições do produto para aceite da devolução, embalagem original, produto
sem uso e nota fiscal.

Processo de solicitação em cinco etapas.

Produto avariado é tratado como falha da Hermex. Nesse caso o frete de
retorno é por conta da Hermex.

## Processo de Reembolso

Categoria Processo, dono Pós-vendas e Financeiro, versão 1.0, status
Validado.

Link: https://app.notion.com/p/Processo-de-Reembolso-432ef7a164a58157b2c6d8714f52475b

Define quando o reembolso é devido e o fluxo em cinco etapas, abertura,
conferência, aprovação financeira, estorno e confirmação.

Prazo de até 10 dias úteis contados da aprovação da devolução.

Estorno na mesma forma de pagamento. Devolução parcial gera reembolso
parcial.

Ressalva registrada, o prazo da operadora do cartão não está sob controle
da Hermex.

## SLA de Entrega por Região

Categoria SLA, dono Logística e Pós-vendas, versão 1.0, status Validado.

Link: https://app.notion.com/p/SLA-de-Entrega-por-Regi-o-432ef7a164a581489a3ae38d58ea32af

| Região | Prazo em dias úteis |
| --- | --- |
| Sudeste | 2 a 5 |
| Sul | 3 a 6 |
| Centro-Oeste | 4 a 7 |
| Nordeste | 6 a 12 |
| Norte | 8 a 16 |

Contagem a partir do dia útil seguinte à confirmação do pagamento,
considerando apenas dias úteis.

Pedido é considerado atrasado quando passa do limite superior da faixa da
região.

## Conferência do SLA contra os dados reais

Comparando o prazo praticado, medido no dashboard, com o prazo publicado
acima.

| Região | SLA | Praticado | Situação |
| --- | --- | --- | --- |
| Sudeste | 2 a 5 | SP 4,08 / MG 5,8 / RJ 6,0 | MG e RJ fora |
| Sul | 3 a 6 | SC 5,0 / PR 5,0 / RS 8,0 | RS fora |
| Centro-Oeste | 4 a 7 | GO 7,0 | no limite |
| Nordeste | 6 a 12 | BA 11,8 / CE 11,75 / PE 11,75 / MA 14,0 | MA fora |
| Norte | 8 a 16 | PA 14,67 / AM 15,67 | dentro |

Quatro estados descumprem o SLA publicado, entre eles dois do Sudeste.

## Próxima revisão prevista

Aplicando a frequência definida no documento de governança, a partir da
última revisão em 10/12/2026.

- SLA de Entrega por Região, mensal, próxima revisão em 10/01/2027
- Política de Devolução, trimestral, próxima revisão em 10/03/2027
- Processo de Reembolso, trimestral, próxima revisão em 10/03/2027

## Observação sobre os dois tipos de SLA

O SLA de entrega por região, descrito acima, é documento diferente do SLA
por categoria de reclamação. O primeiro descreve prazo logístico. O
segundo é o que alimentaria notificação e dashboard por tipo de problema,
e ainda não existe, porque depende da lista final de categorias validada
no mapeamento.
