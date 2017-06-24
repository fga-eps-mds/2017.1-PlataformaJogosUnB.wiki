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
|[US09](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/69)|Não concluída|5|Victor e Artur Bersan|
|[US20](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/82)|Não concluída|5|Rafael e Vinícius|
|[US21](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/85)|Removida do backlog|3|Letícia e Arthur Temporim|
|[TS06](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/issues/57)|Concluída|5|Marcelo e Ícaro|

### 1.2 - Burndown
#### 1.2.1 - Gráfico
![burndown](imagem/sprints/sprint5/burndown.png)

#### 1.2.2 - Interpretação

Apesar de nesta Sprint a maioria das histórias não serem entregues, foi notado maior maturidade da equipe pelo fato de não terem entregues as histórias determinadas porém entregaram um número de issues que estavam pendentes.

### 1.3 - Velocity

![velocity](imagem/sprints/sprint5/velocity.png)

#### 1.3.1 Interpretação

Infelizmente novamente a equipe não conseguiu entregar tudo o que foi planejado, dos 13 pontos levantados apenas 5 foram entregues, deixando uma dívida de 8 pontos.

Também foi removida uma história devido a uma inviabilidade de execução em relação ao facebook.

Em relação a história **08** a dificuldade de execução foi maior do que o previsto, então a dupla não conseguiu finalizar a história. Sobre a história **20** a funcionalidade foi implementada, porém por falta de testes a história não foi aceita. 

### 1.4 - Quadro de conhecimentos

![Conhecimento](imagem/sprints/sprint5/conhecimento.png)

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

![gpa1](imagem/sprints/sprint5/gpa.png)

Assim como na sprint 4, o QM, responsável pela coleta do GPA não a realizou em tempo adequado, fazendo com que não fosse possível obter o valor preciso do GPA no dia 13/06/2017. E dessa forma, pela imagem acima, observa-se que o GPA estava entre os valores de 3.05 e 3.15.

Não houve um crescimento acentuado, quando comparado com o resultado da sprint 4, entretanto, pelos resumos do Pull request que roda a integração contínua, é possível perceber que muitas issues são resolvidas e poucas criadas!

![gpa2](imagem/sprints/sprint5/gpa_1.png)

![gpa3](imagem/sprints/sprint5/gpa_2.png)

![gpa4](imagem/sprints/sprint5/gpa_3.png)

Infelizmente, parte dessas resoluções de issues não foram causadas por melhorias no código, mas sim por deleções de arquivos, ou remoções de trechos de códigos como é possível ver no *trending* fornecido pela ferramenta Code Climate.

![gpa5](imagem/sprints/sprint5/gpa_3_problem.png)

Novamente, pelo problema ocasionado pelo QM não ter coletado as métricas, não foi possível realizar um acompanhamento adequado dos arquivos do backend e do frontend.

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

Nessa sprint, a cobertura de testes do backend subiu novamente em 2%. Além de que foram removidos da análise de cobertura de código os próprios arquivos dos testes, ou seja, os diretórios de `<app>/test/` foram removidos.

Diferentemente das sprints anteriores, houve um grande esforço para implementar os testes de aceitação, entretanto, como a equipe não teve sucesso nesta implementação, a porcentagem de cobertura manteve-se em 0%.

![Imagem](imagem/sprints/sprint5/cobertura.png)

#### 2.2.4 - Cobertura individual por arquivos

Os arquivos que receberam testes foram os de `backend/media/forms`, `backend/media/admin`. Foram implementados mais funcionalidades no backend, entretanto foi utilizada a prática do Test Driven Developer (TDD), para tais funcionalidades e portanto, a cobertur de teste manteve-se.

![Imagem1](imagem/sprints/sprint5/cobertura_1.png)

![Imagem2](imagem/sprints/sprint5/cobertura_2.png)
