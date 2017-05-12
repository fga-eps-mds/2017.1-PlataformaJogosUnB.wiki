## Introdução

Neste projeto será utilizado alguns frameworks da metodologia ágil. Sendo eles: Scrum, Extreme Programming e o Kanbam.

## Scrum 

### Papéis

Os papéis utilizados neste projeto estão representados na tabela abaixo com suas respectivas funções. Dentro dos papéis definidos pelo Scrum, definimos que haveríamos a necessidade de dois Scrum Master no projeto. Esta descisão foi tomada levando se como base a quantidade de membros da equipe do projeto. Pois, somente um representante desse papel acabaria sobrecarregado e poderia não desempenhar suas funções da forma como é esperada. 

|Papel|Funções|
|:---:|-------|
|Scrum Master|<ul><li>Verifica se o pareamento está sendo realizado</li><li>Remove obstacúlos no desenvolvimento</li><li>Comanda os stand ups</li><li>Gerencia commits e branches</li><li>Coleta métricas ao final da sprint</li></ul>
|Product Owner|<ul><li>Aceita ou rejeita pull request</li><li>Fecha as issues</li><li>Define critérios de aceitação para as histórias</li><li>Define planejamento da sprint</li><li>Faz o burndown e análise do mesmo</li><li>Faz resumo da sprint</li><li>Estabelece contato com a cliente</li><li>Documentar Retrospectiva</li><li>Documentar Revisão</li></ul>|
|Developers|<ul><li>Desenvolver história com qualidade</li><li>Testar funcionalidade implementada</li></ul>|
|Quality manager|<ul><li>Manter a qualidade do projeto</li><li>Informar membros de irregularidades que ferem os princípios de qualidade do projeto</li><li>Rodar métricas periodicamente do código</li><li>Cobra commit em que algo deveria ser refatorado mas não foi</li></ul>|


### Daily meeting

A equipe realizará diariamente reuniões rápidas de no máximo 15 minutos, para que possa ser discutidas as atividades já realizadas e que serão executadas.

* O que foi feito: é uma descrição rápida do que o integrante conseguiu realizar após o ultimo Daily Meeting.
* O que está fazendo: relata as atividades desempenhadas no dia e quais são os impedimentos para a conclusão das atividades, relata também o que será feito no restante do dia.
* O que fará: Um curto planejamento das atividades a serem realizadas após a reunião, indicando os principais passos para a conclusão da atividades e/ou resolver os impedimentos descritos anteriormente.

Há uma dificuldade em conseguir consiliar um horário em que todos os membros estejam presentes para o Daily Meeting e portanto serão utilizados dos recursos de [comunicação](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Comunicação). Os membros que tiverem em tal situação e não conseguirem participar, devem se reportar ao Scrum Master e justificar o motivo da ausência.

### Reunião semanal

Para garantir que o conhecimento seja aproveitado entre os membros e que eles possam compartilhar soluções de problemas no desenvolvimento, definiu-se reuniões aos sábados. Com esta reunião de trabalho em equipe, espera-se reduzir as diferenças no nível de conhecimento da equipe, integrar a equipe e aumentar o entrosamento, possibilitar trocas no pareamento para resolução de problemas específicos.

Na terça-feira, tem se o objetivo de realizar a retrospectiva, revisão e o planejamento da sprint.

* Retrospectiva: terá como objetivo capturar pontos positivos e negativos da equipe e quais pontos devem ser melhorados.
* Revisão: busca validar o trabalho resultante da equipe ao final da sprint e indicar o que ficou bom e ruim no produto.
* Planejamento: trata do levantamento de novas histórias, se necessário, mover histórias de usuário do backlog do produto para o backlog da sprint, realizar a pontuação de novas histórias e, se necessário, repontuar histórias que não foram concluídas.

## Extreme programing (XP)

### Programação em Pares

Ao começo de cada sprint é definido pares. Estes deverão revezar entre os papéis de piloto e observador. No _commit_ deverá ser colocado _Signed off by_ de quem estava observando, para dar crédito a dupla e não somente a um membro.

### Integração Contínua

A integração contínua é executada automaticamente sempre que uma mudança é realizada e dado o pull request para a _develop_. A integração contínua é realizada pelo _Travis_, é uma plataforma de Integração Contínua, que é livre para todos os projetos open source hospedados no GitHub. A ferramenta informa se a build esta passando ou se a mesma quebrou.

## Kanban

Para a realização do Kanban no nosso projeto foi utilizado o ZenHub.  Na aba de _Boards_ é possível ver o _Backlog do Produto_ que a equipe tem para fazer em determinada sprint "_To Do_", o que está sendo feito "_Doing_" na sprint, o que está pronto "_Done_" e issue as "_Closed_" que foram aceitas pelo _PO_. 
