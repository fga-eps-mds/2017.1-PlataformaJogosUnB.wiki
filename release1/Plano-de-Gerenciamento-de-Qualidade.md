| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 03/04/2017 | 0.1    | Estruturando o plano de qualidade    | Marcelo Ferreira  |
| 06/04/2017 | 0.2    | Atualização dos tópicos do documento. | Arthur Temporim  |
| 08/04/2017 | 1.0    | Finalização dos tópicos do documento. | Arthur Temporim  |
| 08/04/2017 | 1.1    | Atualização da descrição do PSM. | Arthur Temporim  |
| 09/04/2017 | 1.2    | Definição da documentação de métricas. | Arthur Temporim  |
| 09/04/2017 | 1.3    | Definição da Inspeção de Documentos. | Arthur Temporim  |
| 10/04/2017 | 1.4    | Atualização das tabelas templates e revisão do documento. | Marcelo Ferreira |
| 10/04/2017 | 1.5    | Adição do processo básico de medição. | Marcelo Ferreira |

## Sumário

1. [Introdução](#1-introdução)  
1. [Planejamento](#2-planejamento)  
1. [Garantia de Qualidade](#3-garantia-de-qualidade)  
1. [Controle de Qualidade](#4-controle-de-qualidade)  
1. [Referências](#5-referências)  

## 1 - Introdução

O gerênciamento de qualidade serve para garantir que os requisitos do projeto e produto sejam validados e cumpridos. A determinação das políticas de qualidade, objetivos e responsabilidades, satisfação das necessidades do projeto são feitas nesse documento de gerenciamento de qualidade.

## 2. Planejamento

O Practival Software and Systems Measurement (PSM), será a o processo de medição utilizado para identificação e definição das métricas.

### 2.1 PSM

O PSM é um processo de medição dirigido pelos itens críticos dos projetos. Ele utiliza 2 modelos integrados o **Modelo de Processo** e **Modelo de Informação**.

#### 2.1.1 Modelo de Processo

As atividades desenpenhadas para a garantia da qualidade serão baseadas no processo básico de medição do <i>Pratical Software & Systems Measurement</i> que pode ser visto na imagem abaixo.

![PSM](release1/imagem/psm_process.png)

<center>Figura 1: Processo básico de medição</center>

##### 2.1.1.1. Estabelecer e sustentar compromisso

Esta atividade do **PSM** é para a manutenção e garantia que ele será utilizado e que ele entrega qualidade para o projeto de software.

Nesta etapa do processo se identifica quais são as necessidades de informação da organização.

##### 2.1.1.2. Planejamento da medição

Este planejamento define quais medidas serão coletadas, como serão coletadas e analisadas, reponsáveis pelas coletas de métricas e identificação de quais são as necessidades de informações.

##### 2.1.1.3. Medir

Esta atividade trata da execução do plano de medição executando a coleta das medidas e calculando as medidas derivadas. Também possui a geração dos indicadores o que pode transforma-se em necessidade de novas informações.

##### 2.1.1.4. Verificar e processar medição

Trata-se da análise das medidas observadas e dos indicadores calculados. É nesta etapa em que se deve realizar a criação de possíveis ações de melhoria para garantir que o a qualidade mantenha-se ou cresça.

#### 2.1.2 Modelo de Informação

Estrutura que é usada para definição das medidas que serão utilizadas no projeto.

Este modelo é dividido em 3 camadas:

| Camada | Objeto |
|:------:|:------:|
| **Necessidade de Informação** | Produto de Informação |
| **Conceito Mensurável** | Construção Mensurável |
| **Entidades** | Atributos|

Os seguintes passos devem ser aplicados:

##### 2.1.2.1 Produto de Informação

O produto de informação é a coleção de Contruções Mensuráveis com as suas interpretações.

Este passo deve ser documentado da seguinte forma:

| Necessidade de Informação | Categoria de Informação | Razões |
|:-------------------------:|:-----------------------:|:------:|
| | | | |

#### 2.1.2.2 Construção Mensurável

Este passo consiste na identificação das seguintes entidades:

* Medida Básica

Medida que inclui um único atributo.

Inclui um atributo mensurável de uma entidade, um método para quantificação do atributo e um valor resultante da aplicação do método.

As medidas básicas devem ser documentadas da seguinte forma:

|Campo|Descrição|
|-|-|
|**Nome**|Nome da medida básica coletada|
|**Descrição**|Descreve brevemente a medida|
|**Categoria**|Categoria ao qual se encaixa a medida.|
|**Atributos**|Indicar quais são os atributos associados|
|**Tipo de obtenção**|Subjetiva \| Objetiva|
|**Tipo de escala**|Nominal \| Ordinal \| Intervalo \| Razão|
|**Valores limites**|Indicar os possíveis valores aceitaveis|
|**Unidade**|Unidade de medida da métrica|
|**Método ou procedimento para coleta**|Procedimentos coleta dos dados|
|**Local de armazenamento**|Local de armazenamento das medidas|

* Medida Derivada

Medida que incorpora observações de um atributo, ou informação de 2 ou mais atributos.

Inclui 2 ou mais valores de medidas básicas ou derivadas, uma função matemática de combinação de valores e um valor resultante da função.

As medidas derivadas devem ser documentadas da seguinte forma:

|Campo|Descrição|
|-|-|
|**Nome**|Nome da medida derivada coletada|
|**Descrição**|Descreve brevemente a medida|
|**Categoria**|Categoria ao qual se encaixa a medida.|
|**Atributos**|Indicar quais são os atributos associados|
|**Medidas básicas Relacionadas**|Indicar quais são as medidas básicas associadas|
|**Fórmula de obtenção**|Indicar como pode ser calculada ou obtida|
|**Tipo de escala**|Nominal \| Ordinal \| Intervalo \| Razão|
|**Valores limites**|Indicar os possíveis valores aceitaveis|
|**Unidade**|Unidade de medida da métrica|
|**Método ou procedimento para coleta**|Procedimentos coleta dos dados|
|**Local de armazenamento**|Local de armazenamento das medidas|

* Indicadores

Fornece uma estimativa ou avaliação de atributos em relação com as Necessidades de Informação definidas.

Inclui valores de medidas básicas ou derivadas, um modelo de análise combinando os valores, um valor resultante da aplicação do modelo e um critério de decisão utilizado para avaliar o valor do indicador.

Os indicadores devem ser documentadas da seguinte forma:

|Campo|Descrição|
|-|-|
|**Nome**|Nome do indicador|
|**Descrição**|Descreve brevemente o indicador|
|**Categoria**|Categoria ao qual se encaixa o indicador.|
|**Categorização**|Indicar quais são as medidas associadas|
|**Local de armazenamento**|Local de acesso ao indicador|
|**Análise do indicador**|Indicar quais são os valores aceitáveis|
|**Ações recomendadas**|Descreve quais ações são recomendáveis para a análise do indicador|

##### 2.1.2.3 Atributos

Os atributos de medição são propriedades relevantes para as necessidades de informações. Um ou mais atributos compõem as métricas definidas.

Os atributos das métricas devem ser descritos juntamente com as suas métricas.

### 2.2 Planejamento da Medição

Esse planejamento utiliza métricas que são definidas para gerar informações das necessidades da organização por meio de:

* Identificação dos marcos;

* Relação das métricas entre marcos e entidades;

* Selecionando medições do projeto e processo da organização.


## 3. Garantia de Qualidade

A garantia da qualidade é alcançada por meio da verificação da qualidade dos resultados em medições. Com a execução desse processo, é possível chegar ao aprimoramento dos pressos de qualidade.

A garantia da qualidade será verificada por meio da aplicação do **PSM**.

## 4. Controle de Qualidade

O controle de qualidade é o processo de monitoramento dos resultados das atividades de qualidade, e assim avaliar o desempenho e executar recomendações necessárias.

Após as métricas serem coletadas, a técnica de **Inspeção** deve ser utilizada para o controle de qualidade. Buscando verificar se a qualidade que as métricas indicam realmente são verificadas.

### 4.1. Inspeção

A inspeção consiste no exame do produto para determinar sua conformidade com os padrões definidos. O exame deve ser a verificação das métricas e qualidades esperadas e já definidas.

As inspeções deve ser divida em **Documentos**, **Código** e **Recursos Humanos**

#### 4.1.1. Documentos

A inspeção de Documentos será feita por integrantes do grupo de gerência e pelos monitores, uma revisão em busca de possíveis erros e problemas deve ser aplicada para verificar a qualidade desses artefatos.

Um checklist deve ser gerado para a verificação dos documentos e seu resultado deve ser documentado da seguinte forma:

| Item | Aceito | Negado | Comentário |
|:----:|:------:|:------:|:----------:|
| Organização | | | |
| Gramática | | | |
| Coerência | | | |
| Referências | | | | |

Segue abaixo a descrição de cada item utilizado:

* Organização

Este item deve verificar a organização do documento, índice, itens, subitens, disposição de tabelas, disposição de imagens e outros fatores referêntes à organização do documento.

* Gramática

Este item deve levar em consideração erros gramaticais no documento.

* Coerência

Este item deve verificar se o texto do documento está coerente com todo o documento e com os outros documentos do projeto, verificando se existem informações que não estão coerentes com o projeto.

* Referências

Este item deve verificar se o documento possui referências bibliográficas e se as mesmas são suficientes e relevantes de acordo com seu conteúdo.

#### 4.1.2. Código

Com a aplicação do **PSM** devem ser definidas métricas, e a partir delas devem ser escolhidas ferramentas que auxiliem essa coleta.

Após essa fase de definições, as métricas devem ser coletadas e seus valores interpretados para que as devidas atitudes sejam tomadas.

#### 4.1.3. Recursos Humanos

Com a aplicação do **PSM** devem ser definidas métricas e indicadores para que auxiliem na verificação e acompanhamento da equipe na capacitação técnica e a produtividade individual.

Após a definição e identificação destas métricas, devem ser calculados e observados os indicadores para que a equipe de gerência possa tomar as devidas ações garantindo a qualidade do projeto mantendo os recursos humanos produtivos.

## 5. Referências

PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.

[PSM](http://www.psmsc.com/Prod_MeasurementRelated.asp). Measures for Success: Lessons Learned from Applying PSM. EUA: Department of Defense US Army, 2004.
