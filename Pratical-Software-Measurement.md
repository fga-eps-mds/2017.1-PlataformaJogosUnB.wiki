| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 10/04/2017 | 0.1    | Definindo medidas básicas. | Marcelo Ferreira |


## Sumário

1. [Introdução](#1---Introdução)
1. [Planejamento](#2---Necessidade-de-informação)
1. [Referências](#5-referências)

## 1 - Introdução

Este documento tem como objetivo documentar o planejamento de métricas e garantia da qualidade do projeto determinando as medidas básicas, derivadas e os indicadores.

## 2 - Necessidade de informações

### 2.1 - Objetivos

Como objetivos deste projeto foi identificado dois principais:

* **Capacitação**: os integrantes da equipe são estudantes de Engenharia de Software e de diferentes semestres do curso. Por conta deste fato e que o projeto está inserido num contexto do ambiente acadêmico, tem-se como objetivos identificados no projeto a objetivação de aperfeiçoar os conhecimentos técnicos, inter-pessoais e desenvolvimento das habilidades de aprendizado.

* **Qualidade do produto**: apesar de estar inserido no contexto acadêmico este é um projeto real que será levado a produção ao seu término e portanto deve-se prezar pela qualidade do produto e garantia que atenderá as demandas que o originaram.

### 2.2 - Necessidades de informação

A necessidade de informação foi baseada nos principais objetivos do projeto e como é possível garantir que estes objetivos sejam alcançados.

* **Conhecimento técnico dos integrantes**: é preciso saber quais são os conhecimentos técnicos que a equipe tem e o quanto cada um sabe sobre ele. Deseja-se também saber qual a maturidade dos integrantes no desenvolvimento do software.

* **Qualidade do código**: a qualidade no código reflete a qualidade final do produto no aspecto da performance, estabilidade, confiabilidade entre outros requisitos não funcionais, portanto é preciso saber se o código possui a qualidade de acordo com as medidas a serem definidas.

* **Participação dos integrantes**: deseja-se saber qual a quantidade de contribuição na construção do produto que um integrante fez.

## 3 - Medidas

As medidas identificadas foram os conceitos mensuráveis.

### 3.1 - Medidas básicas

#### 3.1.1 - Quantidade de commits

| | |
|-|-|
|**Nome**|quantidade de <i>commits</i>|
|**Descrição**|total de <i>commits</i> feito por um colaborador no repositório oficial do projeto|
|**Categoria**|Performance do Processo|
|**Atributos**|commit|
|**Tipo de obtenção**|Objetiva|
|**Tipo de escala**|Nominal|
|**Valores limites**|inferior: 0; superior: infinito|
|**Unidade**|commit unitário|
|**Método ou procedimento para coleta**|deve-se realizar uma requisição à [api do GitHub](https://developer.github.com/v3/repos/statistics/) e obter o número de commits|
|**Local de armazenamento**|As medidas devem ser armazenadas na planilha do drive|

#### 3.1.2 - Quantidade de linhas adicionadas

| | |
|-|-|
|**Nome**|quantidade de linhas adicionadas|
|**Descrição**|total de linhas adicionadas por um colaborador no repositório oficial do projeto em cada semana|
|**Categoria**|Performance do Processo|
|**Atributos**|código|
|**Tipo de obtenção**|Objetiva|
|**Tipo de escala**|Nominal|
|**Valores limites**|inferior: 0; superior: infinito|
|**Unidade**|número de linhas por semana|
|**Método ou procedimento para coleta**|deve-se realizar uma requisição à [api do GitHub](https://developer.github.com/v3/repos/statistics/) e obter o número de linhas adicionadas|
|**Local de armazenamento**|As medidas devem ser armazenadas na planilha do drive|

#### 3.1.3 - Quantidade de linhas removidas

| | |
|-|-|
|**Nome**|quantidade de linhas removidas|
|**Descrição**|total de linhas removidas por um colaborador no repositório oficial do projeto em cada semana|
|**Categoria**|Performance do Processo|
|**Atributos**|código|
|**Tipo de obtenção**|Objetiva|
|**Tipo de escala**|Nominal|
|**Valores limites**|inferior: 0; superior: infinito|
|**Unidade**|número de linhas por semana|
|**Método ou procedimento para coleta**|deve-se realizar uma requisição à [api do GitHub](https://developer.github.com/v3/repos/statistics/) e obter o número de linhas removidas|
|**Local de armazenamento**|As medidas devem ser armazenadas na planilha do drive|

#### 3.1.4 - Complexidade ciclomática do código

| | |
|-|-|
|**Nome**|complexidade ciclomática do código|
|**Descrição**|Realiza a contagem da complexidade ciclomática do código avaliando as funções, métodos e classes|
|**Categoria**|Qualidade do Produto|
|**Atributos**|código|
|**Tipo de obtenção**|Objetiva|
|**Tipo de escala**|Nominal|
|**Valores limites**|inferior: 1; superior: infinito|
|**Unidade**|cc|
|**Método ou procedimento para coleta**|deve-se utilizar a ferramenta [radon](http://radon.readthedocs.io/en/latest/commandline.html) para obter estas informações utilizando o seguinte comando: `radon cc .`|
|**Local de armazenamento**|As medidas devem ser armazenadas na planilha do drive|

#### 3.1.5 - Linhas executadas em testes

| | |
|-|-|
|**Nome**|linhas executadas em testes|
|**Descrição**|Realiza a contagem da quantidade de linhas executadas nos testes, ou seja, não verifica as chamadas de função nos testes apenas as execuções das linhas|
|**Categoria**|Qualidade do Produto|
|**Atributos**|código|
|**Tipo de obtenção**|Objetiva|
|**Tipo de escala**|Nominal|
|**Valores limites**|inferior: 0; superior: infinito|
|**Unidade**|linhas testadas|
|**Método ou procedimento para coleta**|deve-se utilizar a ferramenta [pytest-coverage](https://pytest-cov.readthedocs.io/en/latest/) para obter estas informações utilizando o seguinte comando: `pytest --cov-report term-missing .`|
|**Local de armazenamento**|As medidas devem ser armazenadas na planilha do drive|

#### 3.1.6 - Erro na folha de estilo

| | |
|-|-|
|**Nome**|erro na folha de estilo|
|**Descrição**|contagem da quantidade total de erros no código que estão em desacordo com a folha de estilo estabelecida|
|**Categoria**|Qualidade do Produto|
|**Atributos**|código|
|**Tipo de obtenção**|Objetiva|
|**Tipo de escala**|Nominal|
|**Valores limites**|inferior: infinito; superior: 0|
|**Unidade**|pep8 erro|
|**Método ou procedimento para coleta**|deve-se executar o comando do flake8 utilizando a flag --count e obter o resultado final `flake8 --count .`|
|**Local de armazenamento**|As medidas devem ser armazenadas na planilha do drive|

#### 3.1.7 - Contagem de builds quebradas

| | |
|-|-|
|**Nome**|contagem de builds quebradas|
|**Descrição**|contagem da quantidade total de erros na geração das builds pela integração contínua nas branches de desenvolvimento e a estável|
|**Categoria**|Tamanho e Estabilidade do Produto|
|**Atributos**|build|
|**Tipo de obtenção**|Objetiva|
|**Tipo de escala**|Razão|
|**Valores limites**|inferior: 0; superior: infinito|
|**Unidade**|builds|
|**Método ou procedimento para coleta**|acessar a página da ferramenta de integração contínua ([travis-CI](https://travis-ci.org/fga-gpp-mds/2017.1-PlataformaJogosUnB/branches)) e realizar a contagem de builds falhas|
|**Local de armazenamento**|As medidas devem ser armazenadas na planilha do drive|

#### 3.1.8 - Número total de builds

| | |
|-|-|
|**Nome**|número total de builds|
|**Descrição**|contagem da quantidade total de builds geradas pela integração contínua nas branches de desenvolvimento e a estável|
|**Categoria**|Tamanho e Estabilidade do Produto|
|**Atributos**|build|
|**Tipo de obtenção**|Objetiva|
|**Tipo de escala**|Razão|
|**Valores limites**|inferior: 0; superior: infinito|
|**Unidade**|builds|
|**Método ou procedimento para coleta**|acessar a página da ferramenta de integração contínua ([travis-CI](https://travis-ci.org/fga-gpp-mds/2017.1-PlataformaJogosUnB/branches)) e anotar a quantidade de builds exibidas pela ferramenta.|
|**Local de armazenamento**|As medidas devem ser armazenadas na planilha do drive|

* Medida Derivada

|Campo|Descrição|
|-|-|
|**Nome**|Nome da medida básica coletada|
|**Descrição**|Descreve brevemente a métrica|
|**Categoria**|Categoria ao qual se encaixa a métrica.|
|**Medidas básicas Relacionadas**|Indicar quais são as medidas básicas associadas|
|**Fórmula de obtenção**|Indicar como pode ser calculada ou obtida|
|**Tipo de escala**|Nominal \| Ordinal \| Intervalo|
|**Valores limites**|Indicar os possíveis valores aceitaveis|
|**Unidade**|Unidade de medida da métrica|
|**Método ou procedimento para coleta**|Procedimentos coleta dos dados|
|**Local de armazenamento**|Local de armazenamento das medidas|

* Indicadores

|Campo|Descrição|
|-|-|
|**Nome**|Nome da medida básica coletada|
|**Descrição**|Descreve brevemente a métrica|
|**Categoria**|Categoria ao qual se encaixa o indicador.|
|**Categorização**|Indicar quais são as métricas associadas|
|**Local de armazenamento**|Local de acesso às métricas|
|**Análise do indicador**|Indicar quais são os valores aceitáveis|
|**Ações recomendadas**|Descreve quais ações são recomendáveis para a análise do indicador|

## 5. Referências

PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.

[PSM](http://www.psmsc.com/Prod_MeasurementRelated.asp). Measures for Success: Lessons Learned from Applying PSM. EUA: Department of Defense US Army, 2004.
