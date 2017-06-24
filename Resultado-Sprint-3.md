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
|[TS08](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/68)|Concluída|8|Varley e Icaro|

### 1.2 - Burndown
#### 1.2.1 - Gráfico
![burndown](imagem/sprints/sprint3/burndown.png)

#### 1.2.2 - Interpretação

Nesta Sprint a maioria das histórias foram entregues e uma história técnica surgiu, os seguintes fatores descrevem a sprint:

1. A dupla *Varley e Icaro* encontraram um problema e resolveram a história técnica relacionada com a arquitetura do front-end da aplicação. A história técnica foi de **8** pontos, o que justifica o aumento do burndown durante a execução da sprint.

2. O tempo gasto na solução da história técnica impossíbilitou a dupla de alcançar a o que era esperado para a História destinada a eles, por isso a história deles não foi aceita.

3. A funcionalidade de busca também não foi finalizada durante a sprint.

4. **25** dos dos **31** pontos que deveriam ter sido queimados nessa sprint foram alcançados, o que mostra que a equipe está a cada sprint mais madura para alcançar seus objetivos.

### 1.3 - Velocity

![velocity](imagem/sprints/sprint3/velocity.png)

#### 1.3.1 Interpretação

O velocity da equipe está em constante mudança, isso se deve a inexperiência da equipe e erros nos planejamentos das Sprints também. É esperado que a partir da próxima Sprint, sejam entregues todas as Histórias planejadas devido ao grande amadurecimento da equipe nesta segunda fase da disciplina.

1. Foram planejados 10 novos pontos para o projeto e entregues 20. Isso se deve as histórias não entregues na sprint passada.

2. A média veio a decrescer novamente, a integração do React como nova tecnologia vem interferindo no desempenho da equipe.

3. Como é possível ver na tabela de retrospectiva, a equipe se encontra desmotivada, melhorias de motivação foram levantadas para melhorar este ponto.

4. O acréscimo de uma história técnica de 8 pontos também interferiu no velocity.

### 1.4 - Quadro de conhecimentos

![Conhecimento](imagem/sprints/sprint3/conhecimento.png)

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
            <td>Conhecimento distribuído entre os membros</td>
          </tr>
          <tr>
            <td>Sábado Produtivo</td>
            <td>Super pairing surpresa</td>
          </tr>
          <tr>
            <td>Scrum Master</td>
            <td>Integração dos Membros</td>
          </tr>
        </table>
      </td>
      <td>
        <table>
          <tr>
            <td>Distancia entre os membros</td>
            <td>Dispersão</td>
          </tr>
          <tr>
            <td>Sem lanche no sábado</td>
            <td>Má divisão das atividades</td>
          </tr>
          <tr>
            <td>Falta de compromisso com a equipe</td>
            <td>Divisão dos papéis</td>
          </tr>
          <tr>
            <td colspan=2>Pouca Garra no Desenvolvimento</td>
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
            <td>Super Pairing nas audas de GPP / MDS</td>
            <td>Membros terem mais responsabilidade com o projeto</td>
            <td>Bom senso no Stand up</td>
            <td>Marcelo Herton organiza o lanche das reuniões</td>
          </tr>
          <tr>
            <td colspan=4><center>Mostrar durante a Revisão o valor agregado das histórias</center></td>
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

Os indicadores de colaboração dos membros pode ser visto no gráfico dos seguintes repositórios [commits do github API](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/graphs/contributors) o repositório antigo, que armazenava o código do frontend sofreu *merge* no repositório do projeto e portanto, toda a contribuição pode ser acompanhada apenas por este repositório. Neste gráfico cada colaborador da equipe de desenvolvimento obteve uma taxa de contribuição e de colaboração no projeto.

![addrm](imagem/sprints/sprint3/adicoes_e_delecoes.png)

A tabela a seguir mostra a razão de contribuição e razão de colaboração dos membros. Para chegar aos valores desses indicadores foram usados os commits dos desenvolvedores avaliando também o *signed-of-by* de cada commit.

|Membro de MDS|Razão de contribuição|Razão colaboração|
|-------------|---------------------|---------------------|
|Arthur|0|0|
|Artur|0|0|
|Eduardo|1,95|48,67|
|Ícaro|1,93|97,40|
|João|3,56|32,33|
|Letícia|35,75|40,09|
|Marcelo|4,38|8,60|
|Matheus|0,00|0,00|
|Rafael|0,00|0,00|
|Thiago|2,51|31,00|
|Vinícius|2,34|24,25|
|Victor|0,00|0,00|
|Varley|1,69|46,33|

Observa-se que muitos membros ficaram sem contribuição no projeto nessa sprint, e o fato se deve a não conclusão das histórias de usuário, ou por estarem com papeis que impossibilitem a colaboração via código, que seja identificada por este indicador.

Também é notável pela tabela que os commits da equipe de desenvolvimento não modificou-se tanto em relação a Razão de colaboração (quantidades de linhas modificadas), pois a média foi de 41 com desvio padrão de 28.

#### 2.2.3 - Cobertura total do sistema

A cobertura de código do sistema não sofreu alterações desde a sprint anterior, pois as histórias definidas para resolução de problemas no *backend* e que necessitassem dee realizar mudanças não foram aceitas, e portanto não houveram alterações.

**Importante**: Não foi possível coletar a % de cobertura do código do *frontend*, mas é sabido que o valor é de 0%, pois não foi implementado nenhum teste paras as funcionalidades.

![Imagem](imagem/sprints/sprint2/cobertura.png)

#### 2.2.4 - Cobertura individual por arquivos

![Imagem1](imagem/sprints/sprint2/cobertura_1.png)

![Imagem2](imagem/sprints/sprint2/cobertura_2.png)
