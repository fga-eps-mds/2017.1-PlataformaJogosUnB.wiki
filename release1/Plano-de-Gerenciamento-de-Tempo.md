## Histórico de modificações

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|29/03/2017|1.0|Criação do documento|Marcelo Ferreira|
|12/04/2017|1.1|Atualizando informações dos IDP e variação de prazo|Eduardo Nunes|
## Sumário

1. [Introdução](#1---introdu%C3%A7%C3%A3o)
1. [Definição de atividades](#2---defini%C3%A7%C3%A3o-de-atividades)
1. [Sequenciamento das atividades](#3---sequenciamento-das-atividades)
1. [Estimativa de duração das atividades](#4---estimativa-de-recursos-para-as-atividades)
1. [Estimativa de duração das atividades](#5---estimativa-de-dura%C3%A7%C3%A3o--das--atividades)
1. [Método de desenvolvimento do cronograma](#6---m%C3%A9todo-de-desenvolvimento-do-cronograma)
1. [Controlar o cronograma](#7---controlar--o--cronograma)
1. [Referências](#8---refer%C3%AAncias)

## 1 - Introdução

O tempo é um recurso que deve ser gerenciado e seu uso planejado, portanto este documento tem como objetivo definir como será feito o controle  e o gerenciamento de tempo do projeto.

## 2 - Definição de atividades

Para a elaboração de atividades, deve-se ter como documento de entrada a [Estrutura Analítica do Projeto](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Estrutura-Analitica-do-Projeto) que contém todos os entregáveis de valor para o cliente. A partir destes produtos, serão definidas todas as macro e micro atividades para a construção do cronograma.

As atividades no cronograma podem ser agrupadas por grandes marcos ou fases do projeto de forma que fique mais claro a situação atual do projeto. Claramente, estes eventos importantes devem estar explicitados na EAP do projeto para que o cliente possa acompanhar as datas de entrega de valor dos pacotes de trabalho.

## 3 - Sequenciamento das atividades

Para a elaboração adequada do cronograma, deve-se ordenar as atividades definidas o tópico de Definição de atividades e identificar qual é a dependência entre elas. Dessa forma é possível identificar qual o caminho crítico do projeto, ou seja, as atividades que são necessariamente encadeadas e que não podem ser desenvolvidas em paralelo (PMI, 2013).

## 4 - Estimativa de recursos para as atividades

Deve-se estimar quais recursos financeiros, humanos, materiais, energéticos serão alocados para as atividades, entretanto não é necessário especificar exatamente todos os recursos, apenas aqueles que forem necessários a execução da tarefa.

## 5 - Estimativa de duração  das  atividades

A determinação da duração de cada atividade deve basear-se nas técnicas de opinião especializada, que trará a experiência da equipe para a estimativa, e na estimativa de três pontos que considerará as estimativas: otimistas, pessimistas, estimado. Com estas técnicas, é possível calcular a quantidade de tempo que deve ser gasta em cada atividade, considerando o pior e melhor caso, mas dando maior foco no caso em que ocorre igual ao previsto.

A técnica de estimativa de três pontos seguirá a fórmula abaixo sendo possível estimar a duração da atividade chamada de **Distribuição Beta** (PMI, 2013):

  ```Prazo estimado = (Otimista + 4 x Mais provável + Pessimista) / 6```

## 6 - Método de desenvolvimento do cronograma

Ao chegar nesta etapa do planejamento, as atividades a serem executadas por todos da equipe já devem ter sido declaradas e o prazo de conclusão estimado utilizando a Distribuição Beta e assim distribuir as atividades no cronograma aproveitando o máximo possível do tempo disponível e da execução paralela de atividades não dependentes.

## 7 - Controlar  o  cronograma

O monitoramento do andamento das atividades do projeto deve ser feito periódicamente para garantir que a equipe esteja trabalhando de acordo com o planejado. Para que isto seja possível é necessário que hava a determinação de um índice ou taxa de andamento da conclusão de atividades, estes índices devem servir como guia tanto para controlar atividades do cronograma quanto dos artefatos e entregáveis no repositório de documentos do projeto mapeados com as atividades.

O cronograma precisar ter uma forna de controle de atividades, de forma que seja possível definir ações para entregas antecipadas e entregas atrasadas. 

|% conclusão|ícone|descrição|
|-----------|-----|---------|
|0%|:ballot_box_with_check:|Atividade ainda não iniciada, nem pensada na execução.|
|50%|:arrows_clockwise:|Atividade já iniciada porém ainda não concluida, nem revisada.|
|100%|:white_check_mark:|Atividade concluida e revisada.|

Para casos de antecipação, deve-se verificar no cronograma qual a próxima atividade direcionada à responsabilidade do membro, caso ela esteja em dependência com outra atividade não concluida o membro deve procurar estudar, revisar, auxiliar nas demais atividades.

Para os casos de atraso na entrega, a tarefa em questão deverá ser replanejada no cronograma de forma que cause o menor impacto possível no prazo final de entrega, ou em algum caminho crítico. Nos casos em que o atraso é justamente em um destes caminhos, deve-se alocar maior quantidade de recursos para a execução da tarefa de forma a não comprometer o prazo final estabelecido.

A medida de eficiência do projeto é indicador de quando deve acontecer alguma intervenção da equipe de gerência no planejamento para garantir que seja entregue o planejado, no tempo previsto. O índice a ser utilizado deve ser o índice de desempenho de prazos (IDP) que é uma medida de eficiência em relação aos valores agregados para o cliente e valores planejados. 

* IDP<1.0: menos trabalho executado do que o planejado.
* IDP>1.0: mais trabalho foi executado além do planejado.
* IDP=1.0: o trabalho planejado foi igual ao executado, sendo este o esperado pela equipe de gerência.

Equação:

```IDP = ValorAgregado/ValorPlanejado```
 
A variação de prazo representa a diferença entre o valor agregado e o valor planejado.

* VPr<0: demonstra que esta se levando mais tempo para a execução de determinada atividade, o que ocasiona no atraso do projeto. 
* VPr>0: demonstra que esta se gastando menos tempo do que o esperado, ou seja, a equipe esta cumprindo os prazos.
* VPr=0: o prazo planejado foi igual ao executado, sendo este o esperado pela equipe de gerência.

Sendo assim representado pela seguinte equação:
     ```VPr = VA - VP```

## 8 - Referências

PMI. Um  guia  do  conhecimento  em  gerenciamento  de  projetos.  Guia  PMBOK®  5a.  ed.  –  EUA: Project Management Institute, 2013.
