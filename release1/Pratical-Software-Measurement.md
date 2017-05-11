| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 10/04/2017 | 0.1    | Definindo medidas básicas. | Marcelo Ferreira |
| 10/04/2017 | 1.0    | Definindo medidas derivadas e indices. | Marcelo Ferreira |


## Sumário

1. [Introdução](#1---introdução)
1. [Necessidade de informações](#2---necessidade-de-informações)
    1. [Objetivos](#21---objetivos)
    1. [Necessidades de informação](#22---necessidades-de-informação)
1. [Medidas](#3---medidas)
    1. [Medidas básicas](#31---medidas-básicas)
        1. [Quantidade de commits](#311---quantidade-de-commits)
        1. [Quantidade de linhas adicionadas](#312---quantidade-de-linhas-adicionadas)
        1. [Quantidade de linhas removidas](#313---quantidade-de-linhas-removidas)
        1. [Complexidade ciclomática do código](#314---complexidade-ciclomática-do-código)
        1. [Linhas executadas em testes](#315---linhas-executadas-em-testes)
        1. [Erro na folha de estilo](#316---erro-na-folha-de-estilo)
        1. [Contagem de builds quebradas](#317---contagem-de-builds-quebradas)
        1. [Número total de builds](#318---número-total-de-builds)
        1. [Número total de linhas](#319---número-total-de-linhas)
    1. [Medida Derivada](#32---medida-Derivada)
        1. [Razão de alteração de código](#321---razão-de-alteração-de-código)
        1. [Razão de colaboração](#322---razão-de-colaboração)
        1. [Cobertura de testes](#323---cobertura-de-testes)
        1. [Duplicação de código](#324---duplicação-de-código)
        1. [Alteração de arquivos](#325---alteração-de-arquivos)
        1. [Porcentagem de builds quebradas](#326---porcentagem-de-builds-quebradas)
    1. [Indicadores](#33---indicadores)
        1. [GPA](#331---gpa)
        1. [Colaboração do membro](#332---colaboração-do-membro)
        1. [Garantia do funcionamento](#333---garantia-do-funcionamento)
        1. [Maturidade de desenvolvimento](#334---maturidade-de-desenvolvimento)
1. [Referências](#5---referências)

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
|**Valores limites**|inferior: 1; superior: infinito;<br> A complexidade será vista da seguinte forma nos ranks:<br> <ul><li>A(1 - 5)</li> <li>B(6 - 10)</li> <li> C(11 - 20)</li> <li>D(21 - 30)</li> <li>E(31 - 40)</li> <li>F(41+)</li></ul>|
|**Unidade**|cc|
|**Método ou procedimento para coleta**|a contagem é realizada de forma automática pela ferramenta [radon](http://radon.readthedocs.io/en/latest/intro.html#cyclomatic-complexity) quando se utiliza o comando `radon cc .`|
|**Local de armazenamento**|O resultado não será armazenado|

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
|**Método ou procedimento para coleta**|essa medida é coletada pela ferramenta Coveralls, mas pode utilizar a ferramenta [pytest-coverage](https://pytest-cov.readthedocs.io/en/latest/) para obter estas informações utilizando o seguinte comando: `pytest --cov-report term-missing .`|
|**Local de armazenamento**|Ficaram armazenadas na ferramenta do Coveralls|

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

#### 3.1.9 - Número total de linhas

| | |
|-|-|
|**Nome**|número total de linhas|
|**Descrição**|contagem da quantidade total de linhas do software|
|**Categoria**|Tamanho e Estabilidade do Produto|
|**Atributos**|código|
|**Tipo de obtenção**|Objetiva|
|**Tipo de escala**|Razão|
|**Valores limites**|inferior: 0; superior: infinito|
|**Unidade**|linha de código|
|**Método ou procedimento para coleta**|Essa medida é obtida automaticamente por outras ferramentas como o [Radon](http://radon.readthedocs.io/en/latest/commandline.html) ou o [pytest-coverage](https://pytest-cov.readthedocs.io/en/latest/)|
|**Local de armazenamento**|Essa medida será armazenada na plataforma do Codeclimate e Coveralls|

### 3.2 - Medida Derivada

#### 3.2.1 - Razão de alteração de código

| | |
|-|-|
|**Nome**|razão de alteração de código|
|**Descrição**|descreve o índice de adições e remoções que um integrante fez|
|**Categoria**|Performance do progresso|
|**Medidas básicas Relacionadas**|Quantidade de linhas adicionadas, Quantidade de linhas removidas|
|**Fórmula de obtenção**|Linhas adicionadas/Linhas removidas|
|**Tipo de escala**|Razão|
|**Valores limites**|inferior: 0; médio: 1.0; superior: infinito|
|**Unidade**|razão de alteração|
|**Método ou procedimento para coleta**|Obter as medidas básicas e aplicar a fórmula|
|**Local de armazenamento**|As medidas devem ser armazenadas na planilha do drive|

#### 3.2.2 - Razão de colaboração

| | |
|-|-|
|**Nome**|razão de colaboração|
|**Descrição**|descreve a razão entre a soma de mudanças no código e o número de commits.|
|**Categoria**|Performance do progresso|
|**Medidas básicas Relacionadas**|Quantidade de linhas adicionadas, Quantidade de linhas removidas, Quantidade de commits|
|**Fórmula de obtenção**|(Linhas adicionadas+Linhas removidas)/commits|
|**Tipo de escala**|Razão|
|**Valores limites**|inferior: 0; superior: infinito|
|**Unidade**|razão de alteração por commit|
|**Método ou procedimento para coleta**|Obter as medidas básicas e aplicar a fórmula|
|**Local de armazenamento**|As medidas devem ser armazenadas na planilha do drive|

#### 3.2.3 - Cobertura de testes

| | |
|-|-|
|**Nome**|cobertura de testes|
|**Descrição**|porcentagem de cobertura de testes do código|
|**Categoria**|Qualidade do Produto|
|**Medidas básicas Relacionadas**|Linhas executadas em testes, Quantidade total de linhas|
|**Fórmula de obtenção**|(Linhas executadas em testes)/Total de linhas de código|
|**Tipo de escala**|Razão|
|**Valores limites**|inferior: 0; superior: 100|
|**Unidade**|porcentagem de cobertura|
|**Método ou procedimento para coleta**|Essas informações são providas pela ferramenta [Coveralls](https://coveralls.io/github/fga-gpp-mds/2017.1-PlataformaJogosUnB).|
|**Local de armazenamento**|serão armazenados na própria plataforma de coleta|

#### 3.2.4 - Duplicação de código

| | |
|-|-|
|**Nome**|código duplicado|
|**Descrição**|analisa a quantidade de códigos duplicados|
|**Categoria**|Qualidade do Produto|
|**Medidas básicas Relacionadas**|Não se aplica|
|**Fórmula de obtenção**|Não se aplica|
|**Tipo de escala**|Razão|
|**Valores limites**|inferior: infinito; superior: 0|
|**Unidade**|código duplicado|
|**Método ou procedimento para coleta**|essa informação é provida pelo [Codeclimate](https://coveralls.io/github/fga-gpp-mds/2017.1-PlataformaJogosUnB).|
|**Local de armazenamento**|serão armazenados na própria plataforma de coleta|

#### 3.2.5 - Alteração de arquivos

| | |
|-|-|
|**Nome**|arquivos alterados|
|**Descrição**|quantidade de vezes que o arquivo foi alterado nos ultimos 90 dias|
|**Categoria**|Qualidade do Produto|
|**Medidas básicas Relacionadas**|Linhas adicionadas, Linhas removidas|
|**Fórmula de obtenção**|Linhas adicionadas + Linhas removidas|
|**Tipo de escala**|Razão|
|**Valores limites**|inferior: 0; superior: infinito|
|**Unidade**|alteração no arquivo|
|**Método ou procedimento para coleta**|essa informação é provida pelo [Codeclimate](https://coveralls.io/github/fga-gpp-mds/2017.1-PlataformaJogosUnB).|
|**Local de armazenamento**|serão armazenados na própria plataforma de coleta|

#### 3.2.6 - Porcentagem de builds quebradas

| | |
|-|-|
|**Nome**|porcentagem de builds quebradas|
|**Descrição**|avalia a quantidade de builds quebradas em relação ao total de builds das branches principais|
|**Categoria**|Tamanho e Estabilidade do Produto|
|**Medidas básicas Relacionadas**|Quantidade de builds falhas, Número total de builds|
|**Fórmula de obtenção**|Builds falhas / total de builds|
|**Tipo de escala**|Razão|
|**Valores limites**|inferior: 1; superior: 0|
|**Unidade**|alteração no arquivo|
|**Método ou procedimento para coleta**|coletar as duas medidas no repositório das métricas e realizar a conta.|
|**Local de armazenamento**|serão armazenados na própria plataforma de coleta|

### 3.3 - Indicadores

#### 3.3.1 - GPA

| | |
|-|-|
|**Nome**|GPA|
|**Descrição**|é um indicador para a qualidade do código com a duplicação, alterações nos arquivos e complexidade ciclomática|
|**Categoria**|Qualidade do Produto|
|**Categorização**|Complexidade ciclomática, Duplicação de código, Alteração de arquivos|
|**Local de armazenamento**|É armazenado na ferramenta online do Codeclimate|
|**Análise do indicador**|**GPA < 3**: o código está com uma qualidade péssima. <br> **3 <= GPA < 3.5**: valor não aceitável do código com qualidade baixa. <br> **3.5 <= GPA < 3.8**: valor aceitável da medida com qualidade do código média. <br> **3.8 <= GPA**: código com boa qualidade|
|**Ações recomendadas**|**Qualidade péssima**: exige refatoração urgente. <br> **Qualidade baixa**: exige refatoração, mas não urgente. <br> **Qualidade aceitável**: deve-se refatorar na medida que for identificadas oportunidades de melhoria do código. <br> **Qualidade boa**: não exige nenhuma ação.|

#### 3.3.2 - Colaboração do membro

| | |
|-|-|
|**Nome**|Colaboração do membro|
|**Descrição**|é um indicador que utiliza a razão entre adições e remoções com a contribuição em alterações no código|
|**Categoria**|Performance do progresso|
|**Categorização**|Razão de alteração de código, Razão de colaboração, Quantidade de commits|
|**Local de armazenamento**|armazenado em uma planilha do drive|
|**Análise do indicador**|A razão de alteração de código deve ser maior que 1, o contrário pode indicar que a refatoração está muito alto, ou seja, há código ruim sendo produzido. <br> A relação entre Razão de colaboração (RC) e Quantidade de commits (QC) é: <ul><li> RC alto e QC alto: alto índice de contribuição. </li><li>RC alto e QC baixo: contribuição aceitável. </li><li> RC baixo e QC alto: contribuição aceitável </li><li>RC baixo e QC baixo: contribuição abaixo do esperado. </li></ul> A relação com a razão de alteração é:<ul><li>colaboração aceitável, com alto índice de colaboração e razão de código maior que 1: o colaborador contribui com novas funcionalidades.</li><li>colaboração aceitável, com alto índice de colaboração e razão de código menor que 1: o colaborador contribui com melhoria da qualidade do código. </li><li>Outros casos: contribuição não aceitável.</li></ul>|
|**Ações recomendadas**|**Contribuição não aceitável**: conversa com membro identificando os motivos da dificuldade e procurando resolver os impedimentos se possível.|

#### 3.3.3 - Garantia do funcionamento

| | |
|-|-|
|**Nome**|garantia das funcionalidades|
|**Descrição**|é analizada a garantia da correta execução das funcionalidades através dos testes|
|**Categoria**|Quantidade do Produto|
|**Categorização**|Cobertura de testes|
|**Local de armazenamento**|armazenado no Coveralls|
|**Análise do indicador**|é esperado que a cobertura de testes seja superior a 90%. <br>Valores abaixo de 90% não são aceitáveis.|
|**Ações recomendadas**|para coberturas de testes abaixo de 90% deve-se adicionar os testes necessários para garantir a cobertura de 90% na próxima iteração.|

#### 3.3.4 - Maturidade de desenvolvimento

| | |
|-|-|
|**Nome**|maturidade de desenvolvimento|
|**Descrição**|baseada nas builds do projeto definir se a equipe possui maturidade para garantir que o código esteja em acordância com os critérios definidos durante a build|
|**Categoria**|Performance do Processo|
|**Categorização**|Porcentagem de build quebradas, Erro na folha de estilo|
|**Local de armazenamento**|planilha com as medições|
|**Análise do indicador**|Define-se como critérios para a build que os erros da folha de estilo deve ser 0. É esperado que a porcentagem de builds quebradas seja inferior a 10%.|
|**Ações recomendadas**|para quando a porcentagem de builds quebradas nas principais branches (master e development) estiver acima de 10%, deve-se investir em mais treinamentos para evitar mais ocorrências.|

## 5. Referências

PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.

[PSM](http://www.psmsc.com/Prod_MeasurementRelated.asp). Measures for Success: Lessons Learned from Applying PSM. EUA: Department of Defense US Army, 2004.
