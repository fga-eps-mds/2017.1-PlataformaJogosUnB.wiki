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
|[US20](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/82)|Concluída|5|Rafael e Vinícius|
|[US21](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/85)|Concluída|3|Letícia e Arthur Temporim|
|[US25](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/107)|Concluída|8|Matheus Miranda e Varley|
|[US08](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/69)|Concluída|5|Artur Bersan e Victor Leite|
|[US27](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/136)|Concluída|5|Eduardo Nunes e Vinicius Bernardo|
|[US26](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/122)|Concluída|5|Eduardo Nunes e Vinicius Bernardo|
|[TS07](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/135)|Concluída|5|Arthur Temporim e Rafael Bragança|

### 1.2 - Burndown
#### 1.2.1 - Gráfico
![burndown](imagem/sprints/sprint6/burndown.png)

#### 1.2.2 - Interpretação

Apesar de nesta Sprint a maioria das histórias não serem entregues, foi notado maior maturidade da equipe pelo fato de não terem entregues as histórias determinadas porém entregaram um número de issues que estavam pendentes.

### 1.3 - Velocity

![velocity](imagem/sprints/sprint6/velocity.png)

#### 1.3.1 Interpretação

Infelizmente novamente a equipe não conseguiu entregar tudo o que foi planejado, dos 13 pontos levantados apenas 5 foram entregues, deixando uma dívida de 8 pontos.

Também foi removida uma história devido a uma inviabilidade de execução em relação ao facebook.

Em relação a história **08** a dificuldade de execução foi maior do que o previsto, então a dupla não conseguiu finalizar a história. Sobre a história **20** a funcionalidade foi implementada, porém por falta de testes a história não foi aceita.

### 1.4 - Quadro de conhecimentos

![Conhecimento](imagem/sprints/sprint6/conhecimento.png)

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
O GPA geral do projeto foi medido de acordo com a imagem a seguir:

![Imagem1](imagem/sprints/sprint6/gpa.png)

Como é observável na imagem acima, o GPA teve uma queda abrupta do índice 4 para o índice 2.3. O número de Issues identificadas pelas engines da ferramenta apontam que há entorno de 1.100 novos problemas.

O qualidade do código do *backend* não foi alterada, e mantém-se bom, de acordo com os indicadores utilizados pela engine de análise da ferramenta.

![Imagem1_back](imagem/sprints/sprint6/gpa_back.png)

Já o código novo adicionado do *frontend* foi o responsável por abaixar tanto a qualidade do código. Os principais arquivos que estão com a qualidade baixa são os exibidos na imagem abaixo, sendo o pior deles o arquivo [MenuComponent](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/blob/d7ed56ad1af279dc6e23f094e24db02cee321122/frontend/assets/js/layout/MenuComponent.js). <br>
Os problemas apresentados por estes arquivos são causados principalmente por erros na folhas de estilo definidas pelas comunidades do React, Babel e JavaScript. No projeto não havia sido configurada uma ferramenta de análise estática de código para o *frontend*, e portanto, não havia como os desenvolvedores verificarem a todo momento a qualidade do código que estavam desenvolvendo.

![Imagem1_back](imagem/sprints/sprint6/gpa_front.png)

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

![Imagem](imagem/sprints/sprint6/cobertura.png)

#### 2.2.4 - Cobertura individual por arquivos

![Imagem1](imagem/sprints/sprint6/cobertura_1.png)

![Imagem2](imagem/sprints/sprint6/cobertura_2.png)
