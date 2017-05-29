## Sumário

1. [Indicadores de qualidade do processo](#1---indicadores-de-qualidade-do-processo)
    1. [Status das histórias](#1.1---Status-das-histórias)
    1. [Burndown](#12---burndown)
    1. [Velocity](#13---velocity)
    1. [Quadro de conhecimentos](#14---quadro-de-conhecimentos)
    1. [Retrospectiva](#15---retrospectiva)
1. [Indicadores de qualidade do código](#2---indicadores-de-qualidade-do-código)
    1. [Introdução](#21---introdução)
    1. [Indicadores](#22---indicadores)
        1. [GPA](#221---gpa)
        1. [Classes críticas](#222---classes-críticas)
        1. [Colaboração dos membros](#223---colaboração-dos-membros)
        1. [Garantia do funcionamento](#224---garantia-do-funcionamento)
        1. [Cobertura total do sistema](#225---cobertura-total-do-sistema)
        1. [Cobertura individual por arquivos](#226---Cobertura-individual-por-arquivos)
        1. [Histórico de builds](#227---histórico-de-builds)
        1. [Maturidade de desenvolviment0](#228---maturidade-de-desenvolvimento)

## 1 - Indicadores de qualidade do processo

### 1.1 - Status das histórias

|ID|Status|Pontos|Responsáveis|
|:-:|:-----:|:----:|:----------:|
|[US19](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/12)|Concluída|8|João Robson e Vinicius Bernardo|
|[US22](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/6)|Concluída|3|Victor e Thiago|
|[US12](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/32)|Concluída|3|Arthur e Rafael|
|[TS01](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/41)|Não Concluída|5|Marcelo e Letícia|
|[TS02](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/42)|Não Concluída|3|Marcelo e Letícia|
|[TS03](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/43)|Não Concluída|3|Varley e Ícaro|
|[TS04](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/44)|Não Concluída|2|Varley e Ícaro|

### 1.2 - Burndown
#### 1.2.1 - Gráfico
![burndown](imagem/sprints/sprint2/burndown.png)

#### 1.2.2 - Interpretação

Nesta Sprint apenas metade das histórias planejadas foram executadas, pois:

1. Após a finalização da integração entre as tecnologias Django e React, todas as histórias não aprovadas estão relacionadas com o front-end (React). Pois e equipe ainda não tem maturidade no desenvolvimento com esta tecnologia.

2. Colocar mais duplas e histórias voltadas para o front-end do projeto foi a decisão tomada para que mais membros tivessem contato com a tecnologia e nas sprints seguintes o conhecimento se espalhar melhor pela equipe.

3. Com a real implementação do front-end foi possível finalmente visualizar a real "cara" do projeto, então percebeu-se que nenhuma dessas histórias trouxe o valor agregado suficiente para serem aceitas.

### 1.3 - Velocity

![velocity](imagem/sprints/sprint2/velocity.png)

#### 1.3.1 Interpretação

Foi planejado **26** pontos para esta Sprint, pois na Sprint 1 foram entregues **27**. Infelizmente, mesmo levando em conta a informação no velocity a equipe não conseguiu entregar o planejado, como já descrito acima.

### 1.4 - Quadro de conhecimentos

![Conhecimento](imagem/sprints/sprint2/conhecimento.png)

Nesta sprint o conhecimento de React e teste foram as principais mudanças, pois os membros da equipe tiveram maior contato com essas áreas.

### 1.5 - Retrospectiva

<table>
    <tr>
      <th>Positivo</th>
      <th>Negativo</th>
    </tr>
    <tr>
      <td>
        <table>
          <tr>
            <td>Ter 2 Scrum Master</td>
            <td>Aumento no conhecimento</td>
          </tr>
          <tr>
            <td>Pareamento</td>
            <td>Lavar roupa suja</td>
          </tr>
          <tr>
            <td>Pareamento</td>
            <td>Lavar roupa suja</td>
          </tr>
        </table>
      </td>
      <td>
        <table>
          <tr>
            <td>Falta de conhecimento técnico</td>
            <td>Falta de conhecimento da metodologia</td>
          </tr>
          <tr>
            <td>Problemas no pareamento</td>
            <td>Falta de foco em reuniões</td>
          </tr>
          <tr>
            <td>Demora do pull request</td>
            <td>Falha de comunicação entre as duplas, o Scrum master e o Product Owner</td>
          </tr>
          <tr>
            <td>Falta de comunicação com cliente</td>
            <td>Demora para começar as histórias</td>
          </tr>
        </table>
      </td>
    </tr>
    <tr>
      <th>Melhorias</th>
    </tr>
    <tr>
      <td colspan="2">
        <table>
          <tr>
            <td>Definir duplas de acordo com nível de conhecimento e disponibilidade</td>
            <td>Melhorar a organização para o desenvolvimento da história</td>
            <td>Treinamentos</td>
            <td>Melhorar comunicação do planejamento</td>
            <td>Aumentar foco durante reuniões</td>
            <td>Ter mais contato com o cliente</td>
          </tr>
        </table>
      </td>
    </tr>
</table>

## 2 - Indicadores de qualidade do código

### 2.1 - Introdução

Este documento contém a interpretação das métricas e indicadores definidos com a metodologia PSM.

Segue abaixo a interpretação de cada indicador.

### 2.2 - Indicadores

### 2.2.1 - GPA
O GPA geral do projeto foi medido de acordo com a imagem a seguir:

![Imagem1](imagem/sprints/sprint2/gpa.png)

O GPA se manteve em **4**, mesmo resultado da sprint anterior. O número de issues se manteve equivalente, não sendo corrigidas as issues da sprint1. É necessário dar continuidade a esses avanços e fazer as correções das issues.

#### 2.2.2 - Colaboração dos membros

Os indicadores de colaboração dos membros pode ser visto no gráfico dos seguintes repositórios [commits do github API](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/graphs/contributors) e [commits do github Front](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB-FrontEnd/graphs/contributors), no qual cada colaborador da equipe de desenvolvimento obteve uma taxa de contribuição e de colaboração no projeto.

![addrm](imagem/sprints/sprint2/adicoes_e_delecoes.png)

A tabela a seguir mostra a razão de contribuição e razão de colaboração dos membros. Para chegar aos valores desses indicadores foram usados os commits dos desenvolvedores avaliando também o *signedofby* de cada commit.

|Membro de MDS|Razão de contribuição|Razão colaboração|
|-------------|---------------------|---------------------|
|Arthur|0,29|68|
|Artur|0|0|
|Eduardo|0|0|
|Ícaro|0|0|
|João|0,66|82,33|
|Letícia|0|0|
|Marcelo|0|0|
|Matheus|0|0|
|Rafael|3,25|8,5|
|Thiago|0,53|49|
|Victor|0,72|30,94|
|Varley|0|0|
|Vinícius|0,82|87,33|

Alto número de não contribuições deve se ao fato das USs não serem entregues. Tal resultado foi obtido por falta de compromisso dos membros ao projeto devido à optarem por focar em outras disciplinas.

#### 2.2.3 - Cobertura total do sistema

Na imagem abaixo é possível notar que a cobertura total do sistema teve um acréscimo de **3%**. Assim, passou de **86%** para **89%**. O objetivo do projeto é ter uma cobertura mínima de **90%** de código, logo na próxima Sprint esse alvo deve ser alcançado.

![Imagem](imagem/sprints/sprint2/cobertura.png)

#### 2.2.4 - Cobertura individual por arquivos

Nas imagens seguintes é possível checar a cobertura total de cada arquivo em específico.

![Imagem1](imagem/sprints/sprint2/cobertura_1.png)

![Imagem2](imagem/sprints/sprint2/cobertura_2.png)

De todas as classes do projeto, 7 delas estão em estado crítico de cobertura de testes e 2 em estado médio. Portanto, na sprint2 terá foco em aumentar a cobertura de testes de cada uma dessas classes indicadas pelas cores laranja e vermelho na imagem.
