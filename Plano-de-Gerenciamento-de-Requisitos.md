
## Histórico de modificações

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|14/03/2017|1.0|Criação da estrutura base|Arthur Temporim|
|15/03/2017|2.0|Conteúdo do documento adicionado|Arthur Temporim|
|16/03/2017|3.0|Descrição dos requisitos atualizada|Arthur Temporim|

## Sumário

1. [Introdução](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Requisitos#1---introdução)
2. [Requisitos](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Requisitos#2---requisitos)
3. [Atributo dos Requisitos](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Requisitos#3---atributo-dos-requisitos)
4. [Rastreabilidade](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Requisitos#4---rastreabilidade)
5. [Técnicas de Elicitação](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Requisitos#6---técnicas-de-elicitação)
6. [Referências](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Requisitos#7---referências)

## 1 - Introdução

Este documento tem como objetivo descrever todo gerênciamento dos requisitos do projeto, desde a coleta até a implementação do mesmo.
Para que este objetivo seja alcançado é necessário, estabelecer rastreabilidade, escolher atributos de requisitos e por fim a elaboração do plano.

## 2 - Requisitos

Os requisitos do projeto vão além do que apenas Casos de Uso (UC), eles serão classificados em **Problema**, **Necessidades**, **Características**, **Requisitos** e por fim **Caso de Uso**.

Ao chegar no nivel dos casos de uso é possível notar que cada UC define uma sequência de ações realizadas por um sistema que produz um resultado de valor observável para determinado ator.

## 3 - Atributo dos Requisitos

Para controlar as informações associadas a um item de rastreabilidade são usados os atributos de requisitos. Os atributos que srão usados no projeto são:

* Risco

* Benefício

* Esforço

* Estabilidade

* Impacto na Arquitetura

Além disso, cada cama de requisito possui atributos que são usados para descrição dos requisito. Segue abaixo a definição de cada um deles:

### 3.1 - Problema

O problema é a camada mais externa dos requisitos, sua documentação deve conter os seguintes campos:

* Identificador

Deve-se usar a sigla **PB** + **número** do requisito de acordo com a matriz de rastreabilidade.

> PB *n*

* Nome

Nome do requisito;

* Descrição

Descrição do requisito;

### 3.2 - Necessidades

A Necessidade é o requisito que descreve partes do problema a ser atacado, sua documentação deve conter os seguintes campos:

* Identificador

Deve-se usar a sigla **NE** + **número** do requisito de acordo com a matriz de rastreabilidade.

> NE *n*

* Nome

Nome do requisito;

* Descrição

Descrição do requisito;

### 3.3 - Características

A Característica é o requisito que descreve partes da necessidade a ser atacada, sua documentação deve conter os seguintes campos:

* Identificador

Deve-se usar a sigla **CA** + **número** do requisito de acordo com a matriz de rastreabilidade.

> CA *n*

* Nome

Nome do requisito;

* Descrição

Descrição do requisito;

### 3.4 - Requisitos

O Requisito descreve partes da característica a ser atacada, sua documentação deve conter os seguintes campos:

* Identificador

Deve-se usar a sigla **RE** + **número** do requisito de acordo com a matriz de rastreabilidade.

> RE *n*

* Nome

Nome do requisito;

* Descrição

Descrição do requisito;

### 3.5 - Caso de Uso

O caso de uso é o nível mais baixo dos requisitos, a Documentação dos UC devem ser feitas da seguinte forma:

* Identificador

Deve-se usar a sigla **UC** + **número** do requisito de acordo com a matriz de rastreabilidade.

> UC *n*

* Descição


* Ator Principal


* Condições
  * Pré-Condições
  * Pós-Condições


* Fluxo de Eventos
  * Fluxo Básico
  * Fluxo Alternativo
  * Fluxo de Exceção



## 4 - Rastreabilidade

A rastreabilidade serve para rastrear um elemento do projeto com outros elementos correlatos. Para compreender a origem dos requisitos, cada requisito terá uma chave de identificação de acordo com:

1. Problema

2. Necessidade

3. Característica

4. requisito

5. Caso de uso

Dessa forma é possível montar uma matriz de rastreabilidade sabendo a quais níveis superiores cada UC pertence. Por exemplo, o primeiro caso de uso do projeto terá como o valor: 1.1.1.1.1

## 5 - Técnicas de Elicitação

Para conseguir extrair os requisitos do cliente as seguintes técnicas de elicitação de requisitos serão utilizadas:

| | |
|-|-|
|**Brainstorming**|Todos os envolvidos devem expressar tudo o que acham importante para o projeto por um curto período de tempo, cerca de 15 minutos. Após todos os participantes exporem suas ideias, um facilitador conduz o grupo para priorização dos resultados.|
|**Entrevista**|Com a aplicação de entrevistas é possível ter certeza da informação que se deseja alcançar, logo as perguntas devem ser elaboradas com o objetivo de extrair informações do entrevistado.|

## 6 - Referências

[Atividade:  Desenvolver Plano de Gerenciamento de Requisitos. RUP, 2001](http://www.funpar.ufpr.br:8080/rup/process/activity/ac_devra.htm).

[Artefato: Caso de Uso. RUP, 2001](http://www.funpar.ufpr.br:8080/rup/process/artifact/ar_uc.htm).

[Conceitos: Rastreabilidade. RUP, 2001](http://www.funpar.ufpr.br:8080/rup/process/artifact/ar_uc.htm).

[Detalhamento do Fluxo de Trabalho:  Analisar o Problema. RUP, 2001](http://www.funpar.ufpr.br:8080/rup/process/workflow/requirem/wfs_anpr.htm).

[Orientações de Trabalho: Brainstorming e Filtro de Idéias. RUP, 2001](http://www.funpar.ufpr.br:8080/rup/process/workguid/wg_brnst.htm).
