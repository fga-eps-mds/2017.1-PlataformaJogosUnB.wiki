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
|[US09](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/69)|Não Concluída|5|Artur e Letícia|
|[US15](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/71)|Não Concluída|5|João e Rafael|
|[US10](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/70)|Concluída|3|Miranda e Ícaro|
|[US18](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/13)|Concluída|3|Vinicius e Marcelo|
|[US28](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/56)|Não Concluída|3|Victor e Rafael|
|[TS03](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/43)|Concluída|3|Varley e Icaro|

### 1.2 - Burndown
#### 1.2.1 - Gráfico
![burndown](imagem/sprints/sprint4/burndown.png)

#### 1.2.2 - Interpretação

Apesar de nesta Sprint a maioria das histórias não serem entregues, foi notado maior maturidade da equipe pelo fato de não terem entregues as histórias determinadas porém entregaram um número de issues que estavam pendentes.

### 1.3 - Velocity

![velocity](imagem/sprints/sprint4/velocity.png)

#### 1.3.1 Interpretação

O velocity da equipe começa a ficar estável isso deve se ao fato de as sprints estarem sendo melhor planejadas e que a equipe esta encontrando seu ritmo e motivada para aumenta lo.

### 1.4 - Quadro de conhecimentos

![Conhecimento](imagem/sprints/sprint4/conhecimento.png)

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
            <td>Quinta e sábado produtivo</td>
            <td>Pareamento</td>
          </tr>
          <tr>
            <td>Adequação do papéis aos perfis dos membros</td>
            <td>Maior quantidade de reuniões</td>
          </tr>
          <tr>
            <td>Entregas antes do prazo</td>
            <td>Maior quantidade de entregas</td>
          </tr>
          <tr>
            <td>Nivelamento do conhecimento</td>
            <td>Reuniões diárias produtivas e maior comunicação no slack</td>
          </tr>
        </table>
      </td>
      <td>
        <table>
          <tr>
            <td>Descuido da qualidade</td>
            <td>Falha no planejamento</td>
          </tr>
          <tr>
            <td>Compatibilidade de tempo entre os membros da dupla</td>
            <td>Falta de atenção nos merges</td>
          </tr>
          <tr>
            <td>Bersan agoniado</td>
            <td>Organização das pastas</td>
          </tr>
          <tr>
            <td colspan=2>Galera não esta se dedicando ao máximo</td>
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
            <td>Definir bem o que a dupla deve fazer</td>
            <td>Dar o pull na devel antes de dar pull request</td>
            <td>Melhorar comunicação entre os membros na hora de escolher as duplas</td>
            <td>Começar o quanto antes as histórias</td>
            <td>PO e QM ter mais cuidado</td>
            <td>Notificar mudanças críticas no slack</td>
            <td>Ajustar os nomes das pastas</td>
            <td>Reuniões na semana com mais frequência</td>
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
A ferramenta CodeClimate fornece um gráfico resumo para o histórico do GPA e nele é possível ver que no dia de encerramento desta Sprint (06/06/2017), o valor do GPA foi de 2.92.

![gpa4](imagem/sprints/sprint4/gpa.png)

O fato de o valor estar tão baixo se mantém o mesmo, devido a problemática relatada na Sprint 3, em que o eslint não estava devidamente configurado. Porém, após a implantação desta ferramenta, percebe-se que a equipe aumentou o cuidado com a folha de estilo e qualidade do código do React. Como é possível ver no ultimo Pull-Request feito nesta sprint, em que não foram criadas novas Issues.

![gpa_issues](imagem/sprints/sprint4/gpa_issues.png)

O GPA geral da aplicação não foi coletado pelo Quality Manager. A ferramenta impossibilita a gerar o GPA de uma branch diferente da *default*. 

Este problema foi ocasionado pelo fato de terem aceitado outros Pull-Requests, antes que o QM tenha coletado este indicador, pelo fato de só ser gerado ao final da sprint.

#### 2.2.2 - Colaboração dos membros

Os indicadores de colaboração dos membros pode ser visto no gráfico dos seguintes repositórios [commits do github API](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/graphs/contributors) o repositório antigo, que armazenava o código do frontend sofreu *merge* no repositório do projeto e portanto, toda a contribuição pode ser acompanhada apenas por este repositório. Neste gráfico cada colaborador da equipe de desenvolvimento obteve uma taxa de contribuição e de colaboração no projeto.

![addrm]()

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

#### 2.2.3 - Cobertura total do sistema

Da sprint 3 para esta sprint, o sistema do backend sofreu alterações na cobertura de testes. Houve um aumento de aproximadamente 3% na cobertura geral.

Isso se deve aos testes implementados para `backend/game/models`, `backend/media/models` e o uso adequado das classes de Factory disponíves no arquivo `backend/information/factory`.

Os testse que estão críticos e que foram deixados de lado nesta sprint foram os `backend/media/admin`, `backend/game/admin`, `backend/media/forms` e `backend/game/utils/issue_handler` devido a complexidade necessária para testa-los. As demais classes com baixa cobertura, se dão ao fato de possuirem código que futuramente serão removidos.

**Importante**: Não foi possível coletar a % de cobertura do código do *frontend*, mas é sabido que o valor é de 0%, pois não foi implementado nenhum teste paras as funcionalidades.

![cobertura](imagem/sprints/sprint4/cobertura.png)

#### 2.2.4 - Cobertura individual por arquivos

A seguir são apresentados apenas os arquivos que possuem baixa cobertura, pois todos os demais estão com 100% de cobertura.

![cobertura1](imagem/sprints/sprint4/cobertura_1.png)

![cobertura2](imagem/sprints/sprint4/cobertura_2.png)

![cobertura3](imagem/sprints/sprint4/cobertura_3.png)
