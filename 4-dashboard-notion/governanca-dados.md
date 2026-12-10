# Governança de dados, base de conhecimento Hermex Log

| Campo | Valor |
| --- | --- |
| Dono | Zé Mário |
| Aprovador | Diretoria |
| Versão | 1.1 |
| Status | Validado |
| Última revisão | 10/12/2026 |

## 1. Objetivo e escopo

Este documento define quem cuida de cada base de conhecimento, com que
frequência ela é revisada, o que acontece se ela envelhecer e por que a
forma como o conteúdo é escrito importa tanto quanto o conteúdo em si.

O escopo cobre as bases do Notion que alimentam o assistente de
atendimento e o dashboard do pós-venda da Hermex Log. Base fora deste
documento não pode ser usada como fonte oficial de resposta.

Princípio central: uma base só alimenta o assistente quando está com
status Validado e com data de revisão em dia. Rascunho e conteúdo vencido
ficam de fora da base de conhecimento, sem exceção.

## 2. Fontes de verdade atuais

Base 01, Política de Devolução. Prazo de 7 dias, condições do produto,
processo de solicitação.

Base 02, Processo de Reembolso. Etapas, prazo de até 10 dias úteis,
condições de estorno.

Base 03, SLA de Entrega por Região. Faixas de prazo por região e regra de
contagem.

Base prevista, ainda inexistente: Catálogo de Categorias e SLA por
Categoria de reclamação. Depende do fechamento do mapeamento do processo.

As três bases existentes estão em versão 1.0, com status Validado e última
revisão em 10/12/2026, registradas no database Processos Hermex Log no
Notion.

## 3. (a) Responsáveis por base, matriz RACI

Regras aplicadas: todo item tem pelo menos um R, e apenas um A, nunca
dois. Acúmulo de R e A na mesma pessoa é permitido em time pequeno, e é o
que acontece aqui.

| Base | R | A | C | I |
| --- | --- | --- | --- | --- |
| Política de Devolução | Pós-vendas | Diretoria | Financeiro e Jurídico | Vendas, TI e dados, Zé Mário |
| Processo de Reembolso | Financeiro | Diretoria | Pós-vendas e Jurídico | Vendas, TI e dados, Zé Mário |
| SLA de Entrega por Região | Logística | Pós-vendas | Vendas e Logística | Diretoria, TI e dados, Zé Mário |
| Categorias e SLA por Categoria, prevista | Pós-vendas | Diretoria | TI e dados | Vendas, Logística, Zé Mário |

Leitura de cada linha. Na Política de Devolução, o Pós-vendas executa a
política no dia a dia e a Diretoria responde pelo compromisso público com
o cliente. No Processo de Reembolso, o Financeiro executa o estorno e a
Diretoria assume a decisão de liberar dinheiro. No SLA de Entrega, a
Logística negocia prazo com transportadora e o Pós-vendas assume a
promessa feita ao cliente no atendimento.

Papéis transversais que não entram por base. TI e dados responde pela
integração, pelas credenciais e pela cópia do conteúdo que vai ao
assistente, sempre em C ou I, nunca em A, porque não decide política de
negócio. Zé Mário é responsável por manter este documento vivo e por
travar publicação de base vencida. A Diretoria é A das bases por ser a
patrocinadora da missão.

## 4. (b) Frequência de revisão

Prazos máximos, contados da última revisão registrada na propriedade
Última revisão.

| Base | Frequência | Revisão imediata quando |
| --- | --- | --- |
| Política de Devolução | Trimestral | mudar a legislação de consumo |
| Processo de Reembolso | Trimestral | mudar meio de pagamento, regra de estorno ou fluxo de aprovação |
| SLA de Entrega por Região | Mensal | mudar transportadora, sazonalidade ou gargalo operacional |
| Categorias e SLA por Categoria | Mensal | fechamento do mês no dashboard |

Gatilhos de revisão extraordinária, válidos para todas as bases
independente do calendário. Mudança de política interna, precificação ou
meio de pagamento. Reclamação recorrente cuja resposta oficial não está
escrita em nenhuma base. Divergência entre o que a base diz e o que o time
pratica. Abertura de novo canal de atendimento. Qualquer correção feita
direto na resposta do assistente sem passar pela base, o que indica que a
base estava errada.

Regra de vencimento: base que passou da data de revisão muda o status para
Vencido e sai automaticamente da base do assistente até ser revalidada.
Melhor um assistente que admite não saber do que um que responde com
política velha.

Com a última revisão em 10/12/2026, as próximas datas ficam assim. SLA de
Entrega por Região em 10/01/2027, Política de Devolução e Processo de
Reembolso em 10/03/2027.

## 5. (c) Riscos de base desatualizada

O risco central não é o assistente errar, é ele errar com confiança. Base
velha não deixa o modelo em dúvida, ela dá a ele um texto errado, claro e
bem escrito para citar como se fosse verdade. Isso é pior que não ter
resposta, porque o cliente acredita.

Resposta incorreta com aparência de oficial. A base é a fonte citada pelo
assistente. Se o texto está errado, o erro ganha status de política da
empresa, e o cliente vai cobrar isso depois.

Alucinação por lacuna. Quando a base não cobre o caso e a pergunta é
específica, o modelo preenche o vazio. Base desatualizada aumenta a chance
de a pergunta cair em área descoberta, porque ela descreve um processo que
já não existe.

Inconsistência entre canais. Atendente humano usa a política nova,
assistente usa a velha, e o cliente recebe duas respostas diferentes da
mesma empresa. Isso destrói a confiança mais rápido que o erro em si.

Risco financeiro direto. Reembolso e devolução envolvem dinheiro. Prazo ou
condição errada na base vira promessa indevida, e promessa repetida por
escrito em atendimento tem peso comercial e jurídico.

Exposição legal. Política de devolução e reembolso se relacionam ao
direito de arrependimento previsto no Código de Defesa do Consumidor. Base
desatualizada pode fazer o assistente negar um direito do cliente, o que é
bem mais grave que errar para mais.

SLA fantasma. Faixa de prazo desatualizada gera expectativa que a operação
não entrega. O cliente é informado de um prazo que já não vale e cobra a
empresa por ele.

Métrica sem sentido. Se a categoria ou o SLA no dado não corresponde ao
processo real, o dashboard mede uma realidade que não existe. Painel que
parece atualizado e está errado é pior que painel ausente, porque dá falsa
sensação de controle.

Erosão silenciosa. Ninguém percebe que a base envelheceu até o erro
aparecer para o cliente. Sem registro de revisão, o problema é descoberto
tarde, quando já virou reclamação.

## 6. (d) Por que dado semântico alimenta melhor o modelo

Primeiro, o que é cada coisa.

Dado operacional bruto é o registro do que aconteceu. Uma linha de pedido,
um status de entrega, um código de ocorrência, um timestamp. Ele descreve
eventos e estados, não regras nem motivos. Está na forma que o sistema
grava, não na forma que uma pessoa pergunta.

Dado semântico é o dado já interpretado. Texto que explica o que a regra
é, quando ela vale, quais são as exceções e o que fazer em cada caso. Está
em linguagem natural e na forma de uma decisão tomada.

Por que o semântico funciona melhor.

O modelo trabalha com significado, não com schema. Um modelo de linguagem
recebe texto e produz texto. Uma política escrita em linguagem natural já
está na forma que ele consome. Uma tabela de eventos precisa ser
traduzida, e essa tradução é justamente onde o erro entra.

A interpretação já foi feita por gente que conhece o processo. Quando o
Pós-vendas escreve que o produto precisa estar sem uso e com nota fiscal,
ele está condensando anos de decisão. O dado bruto não carrega esse
julgamento, ele só mostra que existiram devoluções aprovadas e negadas.

Ambiguidade do dado bruto vira ruído no prompt. Um status EM_TRANSITO não
informa se aquele trânsito está dentro do prazo do Nordeste ou já estourou
o limite do Sudeste. Sem a regra escrita, o modelo teria que inferir, e
inferir é o começo da alucinação.

Contexto custa caro e precisa valer. Jogar log operacional na base gasta
espaço de contexto com informação que não responde pergunta nenhuma, e o
que sobra para a política real fica menor. Conteúdo semântico é denso em
resposta por palavra.

Rastreabilidade da resposta. Quando o assistente responde citando um
trecho de política, o cliente e o time conseguem verificar. Quando ele
responde a partir de agregação de dado bruto, não existe trecho para
citar, e sem citação não há auditoria.

Redução de alucinação é consequência de cobertura. O modelo inventa quando
falta informação. Base semântica bem escrita cobre as perguntas reais,
inclusive os casos de borda, e o espaço para invenção encolhe.

O que isso significa na prática.

O dado bruto continua essencial, mas para outro trabalho. Ele é
matéria-prima do dashboard: volume, tempo de resposta, reincidência, CSAT.
Para o assistente, o que entra é a camada semântica, que é a regra
escrita, o glossário de termos internos, sinônimos que o cliente usa e
exemplos de resposta correta.

Regra de arquitetura que decorre disso: o assistente não deve consultar a
planilha de respostas para responder política. Ele consulta as bases de
política validadas. A planilha alimenta o dashboard, não a resposta ao
cliente.

## 7. Regras de operação

Quem escreve não aprova. R executa e propõe o texto, A valida e muda o
status para Validado.

Toda base carrega Dono, Versão, Status e Última revisão preenchidos. Base
com campo vazio não entra em produção.

Toda alteração sobe a versão e atualiza a data, mesmo que seja correção de
vírgula, porque o assistente precisa saber que aquele texto mudou.

Correção feita em resposta do assistente tem que voltar para a base no
mesmo dia. Se o time corrigiu o cliente no atendimento, a base estava
errada, e erro corrigido no atendimento e não corrigido na base vai
voltar.

Base com status Vencido não é lida pelo assistente. É a única forma de
garantir que conteúdo velho não seja citado como oficial.

Este documento segue as próprias regras que define. Ele tem Dono,
Versão, Status e Última revisão no topo, e passa pelas mesmas revisões que
impõe às bases.

## 8. Pendências deste documento

Definir quem exatamente ocupa o papel de Jurídico no C. Hoje é um papel
sem nome, e papel sem nome não é consultado na hora que precisa.

Confirmar se a Diretoria quer mesmo acumular o A de todas as bases ou
delegar o A de SLA para o Pós-vendas, o que aceleraria a revisão mensal.

Publicar este documento como página no Notion, com as mesmas propriedades
das bases, para ele ser governado pela regra que ele mesmo define. Hoje
ele existe como arquivo no repositório e como documento no Drive, sem
página no database.

Registrar quem aprovou cada base e em que data, porque a propriedade
Última revisão informa quando a base foi revista, não quem validou.

Estabelecer o baseline das métricas, que segue em aberto e impede medir se
a governança está funcionando na prática.

Criar a base de Categorias e SLA por Categoria, que depende da lista final
de categorias saída do mapeamento.
