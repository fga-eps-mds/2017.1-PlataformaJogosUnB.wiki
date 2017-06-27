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
|:-:|:----:|:----:|:----------:|
|[US01](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/14)|Concluída|1|Eduardo Nunes e Thiago Pereira|
|[US02](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/12)|Não Concluída|8|João Robson e Vinicius Bernardo|
|[US03](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/10)|Concluída|5|Ícaro Pires e Rafael Bragança|
|[US05](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/6)|Não Concluída|1| Não atribuído |
|[TS05](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/11)|Concluída|13|Varley Santana Silva e Victor Leite|
|[US07](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/25)|Concluída|8|Matheus Miranda e Letícia Souza|
|[US14](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/26)|Concluída|3|Thiago Pereira e Eduarod Nunes|

### 1.2 - Burndown
#### 1.2.1 - Gráfico
![burndown](imagem/sprints/sprint1/burndown.png)

#### 1.2.2 - Análise

1. A equipe teve problemas com a tecnologia, então a implementação da funcionalidade demorou mais tempo do que foi previsto para sua solução.

2. A equipe imaginou que uma sprint maior (10 dias), daria tempo de alguma dupla finalizar sua história e pegar a história extra do backlog da *sprint*. Porém este fato não aconteceu. Ipactando no resultado da *sprint*.

3. Apenas 2 histórias não foram entregues nesta *sprint* o que demonstra a evolução da maturidade time em relação as tecnologias.

### 1.3 - Velocity

![velocity](imagem/sprints/sprint1/velocity.png)

#### 1.3.1 Interpretação

1. Foram planejados apenas 11 pontos novos para a sprint 1.

2. Foram entregues 30 pontos, os 28 pontos extras são referêntes as histórias técnicas e de usuário que não foram entregues na sprint passada.

3. A média melhorou de 22 para 26 pontos, isso é reflete a produtividade da equipe.

### 1.4 - Quadro de conhecimentos

![Conhecimento](imagem/sprints/sprint1/conhecimento.png)

1. Nesta sprint não houve grande evolução no conhecimento da equipe, porém os conhecimentos da tecnologia Django foi melhor nivelado entre os membros.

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
            <td>React</td>
          </tr>
          <tr>
            <td>Novo KanBan</td>
            <td>Stand Ups curtos</td>
          </tr>
          <tr>
            <td colspan=2>Contato com Cliente</td>
          </tr>
        </table>
      </td>
      <td>
        <table>
          <tr>
            <td>Pull Request atrasado</td>
            <td>Atividades de outras matérias</td>
          </tr>
          <tr>
            <td>Pontualidade</td>
            <td>Falta de Documentação de Django e React</td>
          </tr>
          <tr>
            <td>Papel do QM muito simples</td>
            <td>Pontuar Histórias</td>
          </tr>
          <tr>
            <td colspan=2>Falta de conhecimento das tecnologias</td>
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
            <td>Definir Histórias de Usuário Menores.</td>
            <td>Scrum Master ser mais pró-ativo.</td>
            <td>Cobrar dinheiro por atrasos dos membros.</td>
            <td>Cumprir tempo limite do Pull Request.</td>
            <td>Melhorar papel do Quality Manager para ajudar no desenvolvimento.</td>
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

![Imagem1](imagem/sprints/sprint1/gpa.png)

Sabendo que o GPA anterior era de **3.57** e a quantidade de issues era de **8**, é possível notar a evolução da qualidade do código, pois o GPA atual é de **4**. O número de issues se manteve equivalente, não por conta da não correção dessas e sim, pelo surgimento de novas na junção dos repositórios o que compreende em sua maioria bibliotecas ou módulos que não são mais necessários.

Mesmo com essas melhorias ainda é necessário dar continuidade a esses avanços e fazer as correções das issues.

#### 2.2.2 - Colaboração dos membros

Os indicadores de colaboração dos membros pode ser visto no gráfico dos seguintes repositórios [commits do github API](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/graphs/contributors) e [commits do github Front](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB-FrontEnd/graphs/contributors), no qual cada colaborador da equipe de desenvolvimento obteve uma taxa de contribuição e de colaboração no projeto.

![addrm](imagem/sprints/sprint1/adicoes_e_delecoes.png)

A tabela a seguir mostra a razão de contribuição e razão de colaboração dos membros. Para chegar aos valores desses indicadores foram usados os commits dos desenvolvedores avaliando também o *signedofby* de cada commit.

|Membro de MDS|Razão de contribuição|Razão colaboração|
|-------------|---------------------|---------------------|
|Arthur|1,63|21|
|Artur|0|0|
|Eduardo|1,61|31,22|
|Ícaro|2,03|69,33|
|João|0|0|
|Letícia|5,04|56,33|
|Marcelo|0,46|65,8|
|Matheus|0,83|34,11|
|Rafael|3,25|8,5|
|Thiago|8,08|27,23|
|Victor|0|0|
|Varley|0|0|
|Vinícius|0|0|

É possível perceber que a razão de contribuição e de colaboração da equipe não aumentou em relação à sprint 0. Isso deve se ao fato das histórias selecionadas haviam um nível alto de complexidade o que levou maior tempo de estudo e menor tempo para colaboração.

#### 2.2.3 - Cobertura total do sistema

Na imagem abaixo é possível notar que a cobertura total do sistema teve um acréscimo mínimo de **0.2%** permanecendo assim em **86%**. O objetivo do projeto é ter uma cobertura mínima de **90%** de código, logo na próxima Sprint esse alvo deve ser alcançado.

![Imagem](imagem/sprints/sprint1/cobertura.png)

#### 2.2.4 - Cobertura individual por arquivos

Nas imagens seguintes é possível checar a cobertura total de cada arquivo em específico.

![Imagem1](imagem/sprints/sprint1/cobertura_1.png)

![Imagem2](imagem/sprints/sprint1/cobertura_2.png)

De todas as classes do projeto, 6 delas estão em estado crítico de cobertura de testes e 2 em estado médio. Os outros arquivos que não são ***views.py*** e ***apps.py***, que estão marcados de vermelho, são arquivos de configuração ou de comandos para ajudar a equipe de desenvolvimento. Portanto, na sprint2 terá foco em aumentar a cobertura de testes de cada uma dessas classes indicadas pelas cores laranja e vermelho na imagem.
