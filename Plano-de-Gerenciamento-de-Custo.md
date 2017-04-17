| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 23/03/2017 | 0.1    | Estruturando o gerenciamento de custos    | Artur Bersan  |
| 28/03/2017 | 0.1    | Definindo as saídas e refinando as entradas    | Artur Bersan  |
| 28/03/2017 | 1.0    | Modularizando o documento    | Artur Bersan  |
| 01/04/2017 | 1.1    | Refatorando treinamentos e recursos humanos    | Artur Bersan  |
| 09/04/2017 | 1.2    | Refatorando calculo de reserva    | Artur Bersan  |
| 11/04/2017 | 1.3    | Refatorando documento | Eduardo Nunes  |
| 11/04/2017 | 1.4    | Atualizando plano de estimativa | Eduardo Nunes  |
| 17/04/2017 | 1.5    | Atualizando sumário    | Artur Bersan  |

## Sumário
1. [Introdução](#1---introdu%C3%A7%C3%A3o)
2. [Processo para gerenciamento dos custos do Projeto](#2---processo-para-gerenciamento-dos-custos-do-projeto)
3. [Regras de medições](#3---regras-de-medi%C3%A7%C3%B5es)
4. [Unidades de medidas](#4---unidades-de-medidas)
5. [Referências](#5-refer%C3%AAncias)

## 1 - Introdução
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Este documento tem como objetivo estabelecer como os custos do projeto serão estimados, determinados e controlados. Servindo assim, como guia para a equipe durante todo o projeto para as questões relacionadas a custos.

## 2 - Processo para gerenciamento dos custos do Projeto
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O PMBOK® Guide - Fifth Edition, define três processos para o gerenciamento de custos de um projeto, sendo esses: Estimar os custos; Definir orçamentos; Controlar custos;
### 2.1 - Estimar os custos  

Este processo é necessário para fazer a estimativa dos custos dos recursos necessários para executar as atividades do projeto. Para estimar os custos utilizaremos as técnicas de:

* Opinião especializada: será obtida dos desenvolvedores e gestores que contenham experiência em desenvolvimento em Django/Python ou em algum framework Javascript. 

* Três pontos: com base nos valores obtidos através da opinião especializada, será calculado utilizando os seguintes pesos: 
	* Mais provável (cM) = 4
	* Otimista (cO) = 1
	* Pessimista (cP) = 1          
	* Calculo pelos Três pontos: ((cM * 4) + c0 + cP) / 6

Com base no valor obtido do calculo dos três pontos, será obtido o valor da estimativa do tempo. Para o calculo do preço/hora de cada aluno deverá ser utilizado a seguinte fórmula::

	Preço/hora de cada aluno = (custo anual por aluno)÷((Créditos da Engenharia de Software ÷ 5 anos) × 15 horas por crédito) 

Portanto, o calculo da estimativa de custo será dado, pela multiplicação do preço/hora de cada aluno e do valor do calculo dos três pontos. Assim, sendo representado pela seguinte fórmula:  

	Calculo da estimativa de custo = ((cM * 4) + c0 + cP)/6 * ((custo anual por aluno)÷(Créditos da Engenharia de Software ÷ 5 anos) × 15 horas por crédito) 

### 2.2 - Definir orçamento
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Para definir o orçamento do projeto será utilizados como base: a [Estrutura Analítica do Projeto(EAP)](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Estrutura-analitica-do-projeto), a estimativa do custo do projeto, o cronograma do projeto, os riscos envolvidos no projeto e as aquisições necessárias ao projeto. Com estes artefatos utilizaremos 3 variáveis que somadas resultaram no orçamento do projeto. Sendo estas:

#### 2.2.1 - Mão de obra:
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Para o custo da mão de obra no projeto deverá ser estabelecido um valor para cada hora trabalhada de cada membro da equipe. Esse valor multiplicado a estimativa de horas que o projeto levará para ser finalizado, resultará no valor planejado do custo da mão de obra do projeto, o qual chamaremos de ***M***.

#### 2.2.2 - Aquisições
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Utilizando os valores da [execução do plano de aquisição](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Riscos), o qual o valor total das aquisições necessárias para a realização do projeto chamaremos de ***A***;

#### 2.2.3 - Risco 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Para definir como estimar os custos gerados através dos riscos do projeto será utilizado a técnica `análise de reservas`. Essa técnica irá ter como arquivo de entrada o documento [riscos do projeto](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Riscos) avaliando como os esses riscos podem afetar o orçamento final do projeto caso eles aconteçam para que esse orçamento tenha uma reserva de prevenção de riscos. O calculo da estimativa será realizado segundo a menor porcentagem definida no [plano de gerenciamento de riscos](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Riscos), seguindo a formula a seguir:

    Risco individual(Rin) = quantificação da probabilidade * tempo ou recurso para recuperar o risco ocorrido
    R = Somatório(Rin)
    Risco por iteração(Ri) = Rin/3

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O custo derivado do risco será somado o custo total do mesmo, dividido pela quantidade de iteração em que ele será analisado.
Portanto, definimos orçamento por iteração como:

    Orçamento = M + A + R
    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A atividade de definir orçamento terá como saída um documento "Estimar custo", no qual deverá haver um tópico a respeito do valor estipulado do orçamento.

### 2.3 - Controlar custos
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Para controlar os custos será utilizado como base: o plano de gerenciamento de custos e informações sobre o desenvolvimento do projeto em relação as metas estabelecidas. 

As variáveis analisadas serão:
* **O valor planejado(VP)**: representa o valor em horas estimado pela gerência do projeto em relação a atividades necessárias para a execução do projeto, na qual os resultados desta estão na planilha de estimativa(LINK).
* **O valor agregado(VA)**: representa o valor do artefato finalizado. Durante cada iteração, uma porcentagem é estimada do quanto foi realizado em relação ao que planejado para a iteração. O valor desta porcentagem multiplicado pelo valor planejado para a iteração resulta no valor agregado do projeto.
* **O custo real(CR)**: representa quanto foi gasto para a finalização de determinado artefato. O valor das horas gastas, coletada pela planilha de horas trabalhadas, multiplicada pelo preço da hora de cada um resulta no CR do projeto.

## 3 - Regras de medições 

### 3.1 - Variação de Custo
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A variação do custo representa a diferença entre o valor agregado e o custo real. Sendo assim representado pela seguinte equação:
    
     VC = VA - CR

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;É esperado que a variação de custos tenha um valor nulo. Para valores de *VC* menor que zero, demonstra que esta se gastando mais do que o esperado, o que acaba por elevar o custo do projeto. Para valores de *VC* maior que zero, demonstra que esta se gastando menos do que o esperado, o que mostra que o custo esta dentro do orçamentado.

### 3.2 - Índices de Desempenho
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Deve-se avaliar o índice de desempenho de custos (IDC) que é uma medida da eficiência de custos.

* IDC<1.0: excesso de custo no trabalho realizado.
* IDC>1.0: desempenho de custo abaixo do esperado.
* IDC=1.0: o valor agregado é igual aos custos planejados.

Sendo o IDC calculado através da equação:

```IDC = ValorAgregado/CustoReal```

## 4 - Unidades de medidas

| Recurso | Unidade de Medida | Cálculo | Precisão
|:---:|:---:|:---:|:---:|
| Integrante da Equipe de Desenvolvimento | Reais (R$) | (Tempo de Trabalho) x (Preço do Tempo de Trabalho) | Para horas de trabalho quebradas como 12:55 ou 12:03 será arredondado para acima os minutos maiores ou igual a 30 e para baixo em outros casos|
| Integrante da Equipe de Gerência | Reais (R$) | (Tempo de Trabalho) x (Preço do Tempo de Trabalho) | Para horas de trabalho quebradas como 12:55 ou 12:03 será arredondado para acima os minutos maiores ou igual a 30 e para baixo em outros casos |


## 5. Referências

PMI. Um  guia  do  conhecimento  em  gerenciamento  de  projetos.  Guia  PMBOK®  5a. ed.  –  EUA: Project Management Institute, 2013.
