| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 23/03/2017 | 0.1    | Estruturando o gerenciamento de custos    | Artur Bersan  |
| 28/03/2017 | 0.1    | Definindo as saídas e refinando as entradas    | Artur Bersan  |
| 28/03/2017 | 1.0    | Modularizando o documento    | Artur Bersan  |
| 01/04/2017 | 1.1    | Refatorando treinamentos e recursos humanos    | Artur Bersan  |
| 09/04/2017 | 1.2    | Refatorando calculo de reserva    | Artur Bersan  |
| 11/04/2017 | 1.2    | Refatorando documento | Eduardo Nunes  |

## Sumário
1. [Entradas](#1-entradas)
2. [Saídas](#2-sa%C3%ADdas)

## 1 - Introdução
Este documento tem como objetivo estabelecer como os custos do projeto serão estimados, determinados e controlados. Servindo assim, como guia para a equipe durante todo o projeto para as questões relacionadas a custos.

## 2 - Processo para gerenciamento dos custos do Projeto
O PMBOK(Referência link) define três processos para o gerenciamento de custos de um projeto, sendo esses: Estimar os custos; Definir orçamentos; Controlar custos;
### 2.1 - Estimar os custos  
Este processo é necessário para fazer a estimativa dos custos dos recursos necessessários para executar as atividades do projeto. Para estimar os custos utilizaremos as técnicas de:
        * Estimativa análoga: será tomado como base, projetos anteriores para obter a projeção da quantidade de horas gastas e custo do projeto. Para a seleção desses projetos será utilizado os seguintes parâmetros: 
            * Projeto desenvolvido em Django/Python;
            * Utilização de algum framework Javascript;
            * Projeto das disciplinas de Gestão de Portfólio e Projeto / Métodos de Desenvolvimento de Software da Faculdade UnB Gama;

Caso o número de projetos que se encaixem nos parametros estabelecidos seja maior que 1(um), passará para a técnica de Três pontos, na qual, pretende se dar maior precisão à estimativa. Caso o número dos projetos seja inferior a 1(um) será utilizada a técninca de opinião especializada para fornecer dados suficientes para utilizar a técnica dos Três pontos. 
* Três pontos: com base nos valores obtidos através da estimativa análoga, será calculado utilizando os seguintes pesos: 
            Mais provável (cM) = 3
            Otimista (cO) = 1
            Pessimista (cP) = 2
            
Calculo final: ((cM*3) + c0 + (cP*2)) / 5

* Opinião especializada: será consultado desenvolvedores e gestores que contenham experiência em desenvolvimento em Django/Python ou em algum framework Javascript, para determinar estimativa sobre atividades estabelecidas;


### 2.2 - Definir orçamento
Para definir o orçamento do projeto será utilizados como base: a Estrutura Analítica do Projeto(EAP), a estimativa do custo do projeto, o cronograma do projeto, os riscos envolvidos no projeto e as aquisições necessárias ao projeto. Com estes artefatos tutilizaremos 3 variaveis que somadas resultaram no orçamento do projeto. Sendo estas:

#### 2.2.1 Mão de obra:
Para o custo da mão de obra no projeto deverá ser estabelecido um valor para cada hora trabalhada de cada membro da equipe. Esse valor multiplicado a estimativa de horas que o projeto levará para ser finalizado, resultará no valor planejado do custo da mão de obra do projeto, o qual chamaremos de M.

#### 2.2.2 Aquisições
Utilizando os valores da execução do plano de aquisição(LINK), o qual o valor total das aquisições necessárias para a realização do projeto chamaremos de A;

#### 2.2.3 Risco 
Para definir como estimar os custos gerados através dos riscos do projeto será utilizado a técnica análise de reservas. Essa técnica terá como arquivo de entrada o documento riscos do projeto avaliando como os esses riscos podem afetar o orçamento final do projeto caso eles aconteçam para que esse orçamento tenha uma reserva de prevenção de riscos. O calculo da estimativa será realizado segundo a menor porcentagem definida no plano de gerenciamento de riscos, seguindo a formula a seguir:

    R = quantificação da probabilidade*tempo ou recurso para recuperar o risco ocorrido

Portanto, definimos orçamento como:

    Orçamento = M + A + R;
    
A atividade de definir orçamento terá como saída um documento "Estimar custo", no qual deverá haver um tópico a respeito do valor estipulado do orçamento.



#### Recursos humanos
O preço da mão de obra gasta no projeto será calculada com base no custo anual de cada aluno da UnB e feito uma relação entre a quantidade de crédito necessário para se terminar o curso e a quantidade de horas gasta por crédito em aula. 

### 1.4 Técnicas mais utilizadas
Essa seção será para estimar o custo da implementação, da definição de arquitetura, levantamento de requisitos e gerenciamento.

As técnicas utilizadas para estimar o custo total serão a estimativa paramétrica representada pela coleta de horas trabalhadas, Bottom-Up representada pelo cálculo do custo de pacotes individuais de atividades para que possa ser somado e calculado o componente maior de trabalho(treinamentos ou implementação ou definição de arquitetura ou levantamento de requisitos ou gerenciamento), utilizando um software de gerenciamento de projetos(planilhas)para o recolhimento de horas.

### 1.5 Informações gerais
Essa seção irá definir os gastos gerais do projeto. Será analisado o preço por se adquirir um computador pessoal com configurações necessárias para desenvolver o projeto e gastos com transporte. Gasto com rede de internet e a hospedagem do projeto em um servidor não serão analisadas por serem gastos que serão disponibilizados pela UnB e a infra do Lappis.

### 1.6 Estimativa de custo de riscos
Para definir como estimar os custos gerados através dos riscos do projeto será utilizado a técnica `análise de reservas`. Essa técnica irá ter como arquivo de entrada o documento [riscos do projeto](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Riscos) avaliando como os esses riscos podem afetar o orçamento final do projeto caso eles aconteçam para que esse orçamento tenha uma reserva de prevenção de riscos. O calculo da estimativa será realizado segundo a menor porcentagem definida no [plano de gerenciamento de riscos](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Riscos), seguindo a formula a seguir:

`quantificação da probabilidade*tempo ou recurso para recuperar o risco ocorrido`

#### Tendo como um exemplo um risco com os seguintes dados:

quantificação da probabilidade: `baixa`

tempo ou recurso para recuperar o risco ocorrido: `30 horas de trabalho`

##### Resultado:

`0.2*(30*15.3) = 91,8`

## 2 Saídas
Essa secção irá definir como as entradas serão analisadas para ser definido o custo final do projeto.
### 2.1 Unidades de medidas

| Recurso | Unidade de Medida | Cálculo | Precisão
|:---:|:---:|:---:|:---:|
| Integrante da Equipe de Desenvolvimento | Reais (R$) | (Tempo de Trabalho) x (Preço do Tempo de Trabalho) | Para horas de trabalho quebradas como 12:55 ou 12:03 será arredondado para acima os minutos maiores ou igual a 30 e para baixo em outros casos|
| Integrante da Equipe de Gerência | Reais (R$) | (Tempo de Trabalho) x (Preço do Tempo de Trabalho) | Para horas de trabalho quebradas como 12:55 ou 12:03 será arredondado para acima os minutos maiores ou igual a 30 e para baixo em outros casos |

### 2.2 Nível de exatidão
Para horas de trabalhos já trabalhadas, a exatidão dependerá do correto preenchimento da planilhas de horas da equipe, já para horas de trabalho prevista, dependerá da correta exatidão por parte da equipe em estimar as horas gastas para desenvolver cada funcionalidade.
