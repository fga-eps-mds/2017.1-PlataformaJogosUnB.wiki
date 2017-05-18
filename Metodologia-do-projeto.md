## Introdução

Neste projeto será utilizado alguns frameworks da metodologia ágil. Sendo eles: Scrum, Extreme Programming e o Kanbam.

## Scrum 

### Papéis

Os papéis utilizados neste projeto estão representados na tabela abaixo com suas respectivas funções. Dentro dos papéis definidos pelo Scrum, definimos que haveríamos a necessidade de dois Scrum Master no projeto. Esta descisão foi tomada levando se como base a quantidade de membros da equipe do projeto. Pois, somente um representante desse papel acabaria sobrecarregado e poderia não desempenhar suas funções da forma como é esperada. 

|Papel|Funções|
|:---:|-------|
|Scrum Master|<ul><li>Verifica se o pareamento está sendo realizado</li><li>Remove obstacúlos no desenvolvimento</li><li>Comanda os stand ups</li><li>Gerencia commits e branches</li></ul>
|Product Owner|<ul><li>Aceita ou rejeita pull request</li><li>Fecha as issues</li><li>Define critérios de aceitação para as histórias</li><li>Define planejamento da sprint</li><li>Faz o burndown e análise do mesmo</li><li>Faz resumo da sprint</li><li>Estabelece contato com a cliente</li><li>Documentar Retrospectiva</li><li>Documentar Revisão</li></ul>|
|Developers|<ul><li>Desenvolver história com qualidade</li><li>Testar funcionalidade implementada</li></ul>|
|Quality manager|<ul><li>Manter a qualidade do projeto</li><li>Informar membros de irregularidades que ferem os princípios de qualidade do projeto</li><li>Rodar métricas periodicamente do código</li><li>Cobra commit em que algo deveria ser refatorado mas não foi</li></ul>|


### Daily meeting

A equipe realizará diariamente reuniões rápidas de no máximo 15 minutos, para que possa ser discutidas as atividades já realizadas e que serão executadas.

* O que foi feito: é uma descrição rápida do que o integrante conseguiu realizar após o ultimo Daily Meeting.
* O que está fazendo: relata as atividades desempenhadas no dia e quais são os impedimentos para a conclusão das atividades, relata também o que será feito no restante do dia.
* O que fará: Um curto planejamento das atividades a serem realizadas após a reunião, indicando os principais passos para a conclusão da atividades e/ou resolver os impedimentos descritos anteriormente.

Há uma dificuldade em conseguir conciliar um horário em que todos os membros estejam presentes para o Daily Meeting e portanto serão utilizados dos recursos de [comunicação](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Comunicação). Os membros que tiverem em tal situação e não conseguirem participar, devem se reportar ao Scrum Master e justificar o motivo da ausência.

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

Para a realização do Kanban no projeto, foi utilizado uma ferramenta chamada ZenHub, que se integra com o github e possibilita gerenciar as issues do projeto. A equipe modificou as atividades oferecidas inicialmente pelo kanban, tendo como resultado final das atividades em:

|Atividade|Descrição|
|:-------:|:-------:|
|New issue|Novas issues que ainda não entraram no backlog da sprint|
|To do|Issues que entraram no backlog da sprint, mas não foram inicializadas|
|Environment configuration|Issue travada por problemas na configuração de ambiente|
|In study|Issue sendo estudada para que seja possível resolver o problema em questão|
|Doing|Issue sendo codada|
|PR awaiting approval|Issue esperando que o PO aceite o pull request|
|Closed|Issue fechada.PO aceitou o pull request|


fornecido pela ferramenta vem inicialmente com o _Backlog do Produto_ que a equipe tem para fazer em determinada sprint "_To Do_", o que está sendo feito "_Doing_" na sprint, o que está pronto "_Done_" e issue as "_Closed_" que foram aceitas pelo _PO_.

## Requisitos

Na metodologia ágil precisa-se, assim como na tradicional, representar os requisitos que foram definidos com os clientes. Para esta representação, serão utilizados épicos, histórias de usuário e issues.

Neste projeto, todos os requisitos serão tratados como Issues no github, e portanto, para diferênciar cada tipo de requisito será feito o uso de *labels* (identificadores) de acordo com a tabela abaixo.

|Requisito|Descrição|Identificadores|Pontuada|
|Épico|Grandes histórias de usuário e técnicas|Epic|Não|
|Histórias de usuário|São os requisitos de forma atômica|User Historie|Sim|
|Histórias técnicas|Dívidas técnicas do projeto ou requisitos não funcionais descritos de forma atômica|Technical Historie|Sim|
|Issues|Podem ser problemas ou melhorias a serem realizadas no sistema identificado por usuário e desenvolvedores|bug, enhancement|Sim|

![requirements](imagem/requirement.png)

### Épicos

Os épicos são histórias de usuário extremamente grandes ou que não possuem detalhamento de forma que possibilite sua divisão em histórias menores. Quando um épico é decomposto em hitórias menores, ele é mantido para determinar a rastreabilidade das novas histórias criadas e o impacto que elas podem causar ao serem modificadas.

Portanto, para este trabalho, cada épico representa um conjunto de histórias de usuário que juntas representam uma ou mais funcionalidades do sistema. É possível ter Issues associadas diretamente aos épicos, pois podem surgir problemas que não estejam associados a nenhuma história de usuário.

### Histórias de usuário

As histórias de usuário são artefatos usados para realizar a descrição dos requisitos do cliente nas metodologias ágeis. Não há definição do nível de detalhamento, tamanho, complexidade que uma história pode ter, pois devido ao alto nível de contato com o cliente a equipe pode definir histórias mais genericas pois os desenvolvedores sabem o que ela representa.

Apesar de não haver definição do tamanho máximo que uma história deva ter, neste projeto espera-se que as histórias de usuária sejam pequenas e representem pequenas modificações no sistema. Quando uma história ficar muito grande ou complexa, esta deve ser tratada como um épico para que possa ser decomposta e facilitar o trabalho da equipe na implementação, rastreamento e planejamento do esforço.

As histórias de usuário vão representar funcionalidades do sistema e alterações que agregem valor ao cliente, as que não cumprirem este requisito serão classificadas como histórias técnicas.

### Histórias técnicas

Neste projeto, há histórias técnicas que representam as dívidas técnicas da equipe, issues que são extremamente grandes e complexas que não representam funcionalidades, representações de grandes mudanças arquiteturais ou de tecnologia do projeto.

Os requisitos não funcionais do sistema devem ser implementados juntamente com as histórias de usuário definidas, entretanto caso haja algum desses que não possam ser associados como tarefa de implementação de um requisito funcional, este deverá ser representado como história técnica.

### Issues

Issues são problemas, melhorias, modificações pequenas a serem resolvidas no projeto. As issues não são decomposições de histórias de usuários, nem histórias técnicas, nem de épicos, as issues definem assustos, tarefas que surgiram durante a execução do projeto que devem ser resolvidas.

Neste projeto, o prórpio cliente e colaboradores externos podem descrever e submeter Issues no repositório para que o time possam resolver.

Deve-se categorizar as issues como sendo bugs ou enhancement, pois a prioridade é a resolução dos bugs encontrados no sistema. Caso uma Issue de bug seja muito grande ou complexa de ser resolvida, esta pode se tornar uma história técnica e caso ocorra o mesmo para uma de enhancement, ela pode se tornar uma história de usuário.

Issues devem ser resolvidas durante a execução da sprint e devem ser adicionadas ao *milestone* que foi concluida para que seja evidênciado o esforço da equipe naquela semana.

Issues devem estar associadas aos épicos ou várias histórias de usuário, pois assim é possível identificar os impactos que a issue causará no projeto.

## Marcos

Comumente durante o desenvolvimento ágil, utiliza-se de padrões para determinar os marcos que aconteceram no projeto. Os padrões utilizados são as *milestones*, *releases* e para o código estável *tags*. No nosso projeto será usada apenas as *milestones* para representar os marcos do projeto.

Neste projeto serão utilizadas *milestones* para representar os marcos temporais do projeto. O período de cada *sprint* será determinada como uma *milestone* em que o fim da sprint é a data final da *milestone*. Definiu-se dessa forma pois, para o projeto, cada marco desse determina a entrega de mais funcionalidades, melhorias e correções de bugs para o cliente, através do deploy contínuo.

Serão associadas histórias, issues a uma *milestone* que conseguiram ser resolvidas na sprint. Dessa forma é possível identificar todo o trabalho realizado pela equipe naquele periodo que foi entregue ao cliente.
