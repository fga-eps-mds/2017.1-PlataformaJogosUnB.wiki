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
|[TS01](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/41)|Concluída|5|Eduardo, Letícia, Varley, Ícaro|
|[TS02](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/42)|Concluída|3|João e Letícia|
|[TS03](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/43)|Não Concluída|3|Varley e Ícaro|
|[TS04](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/44)|Concluída|2|Vinicius e Thiago|
|[TS06](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/57)|Concluída|5|Matheus e Artur|
|[TS07](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/59)|Concluída|2|Matheus e Artur|
|[US28](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/56)|Não Concluída|3|Victor e Rafael|

### 1.2 - Burndown
#### 1.2.1 - Gráfico
![burndown](imagem/sprints/sprint3/burndown.png)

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
            <td>Pareamento</td>
            <td>Aprendizado</td>
          </tr>
          <tr>
            <td>Pizza</td>
            <td>Lavar roupa suja</td>
          </tr>
          <tr>
            <td>Pontualidade</td>
            <td>Stand Up</td>
          </tr>
          <tr>
            <td colspan=2>Conto com o cliente</td>
          </tr>
        </table>
      </td>
      <td>
        <table>
          <tr>
            <td>Centralização do conhecimento</td>
            <td>Dispersão</td>
          </tr>
          <tr>
            <td>Entregas atrasadas</td>
            <td>Não aplicação do Paremaneto</td>
          </tr>
          <tr>
            <td>Alta carga de disciplinas</td>
            <td>Pagar $ por atrasos</td>
          </tr>
        </table>
      </td>
    </tr>
    <tr>
      <th colspan=2><center>Melhorias<center></th>
    </tr>
    <tr>
      <td colspan="2">
        <table>
          <tr>
            <td>Planejar Treinamentos para a equipe</td>
            <td>Membros terem mais responsabilidade com o projeto</td>
            <td>Equipe do front-end se organizar melhor</td>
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

![Imagem1](imagem/sprints/sprint3/gpa.png)

Como é observável na imagem acima, o GPA teve uma queda abrupta do índice 4 para o índice 2.3. O número de Issues identificadas pelas engines da ferramenta apontam que há entorno de 1.100 novos problemas.

O qualidade do código do *backend* não foi alterada, e mantém-se bom, de acordo com os indicadores utilizados pela engine de análise da ferramenta.

![Imagem1_back](imagem/sprints/sprint3/gpa_back.png)

Já o código novo adicionado do *frontend* foi o responsável por abaixar tanto a qualidade do código. Os principais arquivos que estão com a qualidade baixa são os exibidos na imagem abaixo, sendo o pior deles o arquivo [MenuComponent](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/blob/d7ed56ad1af279dc6e23f094e24db02cee321122/frontend/assets/js/layout/MenuComponent.js). <br>
Os problemas apresentados por estes arquivos são causados principalmente por erros na folhas de estilo definidas pelas comunidades do React, Babel e JavaScript. No projeto não havia sido configurada uma ferramenta de análise estática de código para o *frontend*, e portanto, não havia como os desenvolvedores verificarem a todo momento a qualidade do código que estavam desenvolvendo.

![Imagem1_back](imagem/sprints/sprint3/gpa_front.png)

As funcionalidades foram aceitas, pois houve um grande problema no gerenciamento da qualidade por não configurar antes do início do desenvolvimento uma ferramenta para isto. Como as funcionalidades estavam prontas, o Quality Manager realizou uma análise manual do código para identificar possíveis problemas durante o pull-request, e definiu que os problemas indicados pela ferramenta não são agravantes para as funcionalidades, como exemplo: não há alto grau de complexidade cliclomática, muitas duplicações de código, auto acoplamento entre os componentes e definiu aceitar as requisições de *merge*.
<br>Como consequência, a equipe criou uma Issue de enhancement para garantir que os problemas sejam resolvidos o quanto antes. [Issue](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/67).

#### 2.2.2 - Colaboração dos membros

Os indicadores de colaboração dos membros pode ser visto no gráfico dos seguintes repositórios [commits do github API](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/graphs/contributors) e [commits do github Front](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB-FrontEnd/graphs/contributors), no qual cada colaborador da equipe de desenvolvimento obteve uma taxa de contribuição e de colaboração no projeto.

![addrm](imagem/sprints/sprint2/adicoes_e_delecoes.png)

A tabela a seguir mostra a razão de contribuição e razão de colaboração dos membros. Para chegar aos valores desses indicadores foram usados os commits dos desenvolvedores avaliando também o *signed-of-by* de cada commit.

|Membro de MDS|Razão de contribuição|Razão colaboração|
|-------------|---------------------|---------------------|
|Arthur|0|0|
|Artur|0|0|
|Eduardo|0|0|
|Ícaro|0|0|
|João|0|0|
|Letícia|0|0|
|Marcelo|0|0|
|Matheus|0|0|
|Rafael|0|0|
|Thiago|0|0|
|Victor|0|0|
|Varley|0|0|
|Vinícius|0|0|

#### 2.2.3 - Cobertura total do sistema

![Imagem](imagem/sprints/sprint2/cobertura.png)

#### 2.2.4 - Cobertura individual por arquivos

![Imagem1](imagem/sprints/sprint2/cobertura_1.png)

![Imagem2](imagem/sprints/sprint2/cobertura_2.png)
