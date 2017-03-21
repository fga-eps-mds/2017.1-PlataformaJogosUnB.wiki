## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|09/03/2017|0.5|Elaboração do documento| Eduardo Nunes |
|19/03/2017|0.9|Detalhamento do ciclo de vida do projeto e melhoria do plano de mudanças | Marcelo Ferreira |

## 1 - Introdução 
### Objetivo
Este documento, tem como objetivo integrar informações a respeito do gerenciamento do projeto. Definindo neste, os planejamentos para a realização do projeto da Plataforma de Jogos da Universidade de Brasília.

### Justificativa
Para o planejamento inicial do projeto, é preciso ter uma visão geral do que será feito, dos recursos alocados, de como lidar com mudanças, stakeholders, riscos e é necessário determinar como será a forma de trabalho ao longo da execução do projeto. Portanto este documento sumariza todos os planejamentos necessários para a realização do projeto.

## 2 - Ciclo de vida do projeto    
O projeto da Plataforma de Jogos da Universidade de Brasília, terá duas metodologias de desenvolvimento distintas em períodos diferentes, nomeadas de: processo unificado e ágil. Será utilizada uma metodologia por vez para execução do projeto, na primeira metade do ciclo de vida do projeto serão seguidos os princípios do processo unificado, portanto na segunda metade serão seguidos os princípios das metodologias ágeis.
    
### Primeira fase
Na primeira etapa, metodologia de processo unificado, na perspectiva do desenvolvimento será utilizado o framework Rational Unified Process (RUP), este fornece processos a serem seguidas pelos membros da equipe de desenvolvimento de software com o objetivo de guiar a produção do software. 
O RUP está organizado em quatro grandes fases: Iniciação, Elaboração, Construção e Transição (RUP, 2001). Um projeto de software que siga essa metodologia executará essas fases repetidamente, entretanto neste projeto será executada até a primeira iteração da Construção. Ao concluir esta etapa o projeto mudará para as metodologias ágeis.
As fases da metodologia processo unificado são de acordo com o Rational Software Corporation (2001):

* Concepção: momento em que o maior esforço está nas atividades de modelagem de negócios e elicitação de requisitos.
* Elaboração: o maior esforço está concentrado no planejamento e modelagem da arquitetura da solução: definição dos componentes, identificação dos serviços a serem utilizadas. Está presente também a atividade de programação, que irá testar a arquitetura proposta.
* Construção: etapa que constrói-se o software com grande foco nas atividades de programação e teste em cada iteração.
* Transição: é o ponto em que se faz a entrega do software com implantação no ambiente definido e treinamentos dos usuários.

Todo o planejamento, monitoramento e controle do projeto será feito utilizando o PMBOK® Guide - Fifth Edition. Este é organizado em 5 grupos de processos: Iniciação, Planejamento, Execução, Monitoramento e controle e Encerramento. Que serão seguidas pela equipe de gerenciamento. Os grupos de processos são de acordo com MEDEIROS e PMBOK® Guide:

* Iniciação: atividades para elaboração de novas fases ou novos projetos, caso seja projeto existente é quando há a decisão da continuidade ou não dele. É definido o escopo inicial e os recursos iniciais que serão alocados. 
* Planejamento: definição do escopo do projeto, definição dos objetivos, elaboração dos planos para alcançar o sucesso no projeto. Define como será monitorado, controlado os recursos do projeto e o escopo.
* Execução: processos que definem como executar o que foi definido no plano de gerenciamento do projeto. Momento em que os planos são modificados para ajustar aos fatores internos e externos que o projeto.
Controle e Monitoramento: faz-se o acompanhamento, revisão, regulação e medições do desempenho. Auxilia na identificação das mudanças necessárias no planejamento. Foca-se no monitoramento e acompanhamento individual.
* Encerramento: contém atividades para a finalização de todos os outros processos e o encerramento de uma fase ou do projeto. Neste grupo de processo incluem-se atividades para elaboração de relatórios sobre lições aprendidas e arquivação de artefatos importantes.

### Segunda fase

Na segunda fase de execução deste projeto, todo o planejamento realizado na fase 1 deverá ser seguido, entretanto será mudado parcialmente a forma de monitoramento e controle. A diferença é que para o desenvolvimento de software serão utilizados os princípios, práticas e guias ágeis.

Diferentemente da fase anterior, aqui o monitoramento será realizado no ponto de vista da produtividade, qualidade do grupo. O manifesto ágil que guia esta metodologia é: “Indivíduos e interações mais que processos e ferramentas; Software em funcionamento mais que documentação abrangente; Colaboração com o cliente mais que negociação de contratos; Responder a mudanças mais que seguir um plano;” - (BECK et. al, 2001)

Apesar de considerarem mais importante o que está no início dos períodos, eles não desconsideram o que está ao final. Desta forma, haverá mudança na forma de trabalho.

Para se adequar ao princípios ágeis, será utilizado o framework adaptativo Scrum. Os papéis definidos no RUP serão deixados de lado existindo apenas a figura do dono do produto, que possui os requisitos e o scrum chefe que é responsável por auxiliar a equipe no desenvolvimento. Portanto, todas as equipes serão responsáveis por desenvolver a aplicação e testá-la (SCHWABER e SUTHERLAND, 2013).

O projeto será encerrado seguindo as metodologia ágil, com pequenas entregas constantes ao cliente. Caracteriza-se a entrega final ao cliente a entrega do ultimo dia do projeto definido no (cronograma)[https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/cronograma].

## 3 - Plano de gerenciamento de mudanças
O projeto está sujeito às mudanças em qualquer momento de sua elaboração e execução. Como o ciclo de vida do projeto está separado em duas principais metodologias. Em cada uma delas haverá uma forma diferenciada lidar com as mudanças de escopo e recursos, visto que não é possível haver mudanças de tempo.

Na primeira fase do projeto, as mudanças serão avaliadas pela equipe de gerenciamento. Será considerada os impactos sobre o custo, o esforço da equipe necessário para atendimento desta mudança e o impacto sobre a [árvore de requisitos](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Arvore-de-Requisitos). 
A execução destas atividades deve ter como resultado a elaboração de um relatório técnico de mudança adaptado de Brasil (2013):

* **Requerente da mudança :** pessoa ou fator que provocou a mudança.
* **Responsável pela análise :** nome dos responsáveis pelo relatório.
* **Motivo: ** explicitar os motivos que levaram a origem da necessidade da mudança.
* **Impactos nos requisitos :**deverá ser explicitado quais são os impactos na mudança, indicando quais requisitos serão afetados por ela.
* ** Ações necessárias para mudança: ** determina um procedimento ou conjunto de procedimentos necessários para efetuar a mudança desejada.
* **Tempo estimado: ** tempo estimado para execução da mudança
* **Custo estimado: ** custo estimado para realizar a mudança
* **Prioridade: ** determina a urgência da mudança, podendo ser: baixa, média, alta, urgente


Na segunda fase do projeto, como será seguida a metodologia ágil, toda semana haverá reuniões com o time, no qual será discutido quais serão as funcionalidades a serem implementadas na semana seguinte. Portanto, a responsabilidade por analisar a mudança é distribuída a toda a equipe do projeto. Não será necessário gerar relatório técnico da mudança, sendo documentada apenas como forma de Histórias de usuário e técnica que viabilizem sua implementação.

## 4 - Plano de gerenciamento de configuração 
[incluir link para o documento citado].

## 5 - Manutenção da Integridade das Linhas de Base

Para a manutenção da integridade das principais linhas de base do projeto. Decidimos abordar da seguinte forma em relação ao:

* Escopo, para que tenha se controle, que o desenvolvimento do projeto não esteja fugindo do escopo acordado com o cliente, haverá verificações e validações dos artefatos desenvolvidos com o mesmo. E para garantir que não haja esforços que fujam do escopo do projeto será avaliado a partir da rastreabilidade dos requisitos a necessidade de certa ação. Caso o cliente deseje fazer fazer alguma mudança no escopo do projeto, será acionado o {plano de gerenciamento de mudança}, sendo avaliado o impacto de tal mudança no projeto, caso o cliente queira assumir os riscos será implementado a mudança. Caso contrário, nada será feito.

* O cronograma, será avaliado se as atividades planejadas estão sendo executadas dentro do tempo determinado, referentes ao {plano de cronograma}.

* O custo, será gerenciado com medições feitas através de planilhas que registram o custo de cada atividade e o cálculo do valor agregado e das aquisições realizadas.

## 6 - Comunicação entre as partes interessadas 
[incluir link para o documento citado].

## 7 - Linha de base do escopo
1. Declaração de escopo do projeto
[incluir link para o documento citado].
2. EAP
[incluir link para o documento citado].

## 8 - Linha de base do cronograma
[incluir link para o documento citado].

## 9 - Linha de base de custos
[incluir link para o documento citado].

## Referências
[RUP, 2001] Rational Software Corporation , Rational Unified Process. 2003. Acessado em 19 de Março de 2017. Disponível em: http://www.funpar.ufpr.br:8080/rup/index.htm

[MEDEIROS, MEDEIROS, Higor. Grupos de Processos segundo o PMBoK. Acessado em 19 de Março de 2017. Disponível em: http://www.devmedia.com.br/grupos-de-processos-segundo-o-pmbok/27106

BECK, Kent, et. al. Manifesto for Agile Software Development. Acessado em: 19 de Março de 2017. Disponível em:  http://agilemanifesto.org

SCHWABER, Ken e SUTHERLAND, Jeff. Guia do Scrum ™. 2013. Acessado em: 19 de Março de 2017. Disponível em: http://www.scrumguides.org/docs/scrumguide/v1/Scrum-Guide-Portuguese-BR.pdf

Brasil. Tribunal Regional do Trabalho (3. Região). Manual de gerenciamento de projetos. Assessoria de Planejamento Estratégico. – Belo Horizonte, Minas Gerais.  2013. Acessado em: 19 de Março de 2017. Disponível em: https://www.trt3.jus.br/download/gestao_estrategica/manual_gerenciamento_projetos2013.pdf

