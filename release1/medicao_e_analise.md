| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 19/04/2017 | 1.0    | Estruturando o gerenciamento de estimativa de custo | Arthur, Artur, Eduardo, Marcelo, Matheus |
| 19/04/2017 | 1.1    | Descrição da garantia do funcionamento adicionada | Arthur Temporim |
| 19/04/2017 | 1.2    | Adição da colaboração dos membros | Marcelo Ferreira |

## Sumário

1. [Introdução](#1-introdução)
1. [Indicadores](#2-indicadores)
    1. [GPA](#11-gpa)
    1. [Colaboração dos membros](#12-colaboração-do-membro)
    1. [Garantia do funcionamento](#13-garantia-do-funcionamento)
    1. [Maturidade de desenvolvimento](#14-maturidade-de-desenvolvimento)
1. [Conclusões](#2-conclusões)

## 1. Introdução

Este documento contém a interpretação dos métricas e indicadores definidos anteriormente com a metodologia PSM.

Segue abaixo a interpretação de cada indicador.

## 1. Indicadores

### 1.1. GPA
O GPA geral do projeto foi medido de acordo com a imagem a seguir:
 
![Imagem1](release1/imagem/code_climate_iteracao3.png)

De acordo com o apresentado na imagem, e o que foi definido no [Plano de Gerenciamento de Qualidade](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Pratical-Software-Measurement), o código apresentado possui uma qualidade péssima, ou seja, há necessidade urgente de refatoração de código na segunda release.

#### 1.1.1. Classes críticas

![Imagem1](release1/imagem/gpa/classes_nivel_D_iteracao3.png)

O maior problema apresentado, é a quantidade de duplicação de código dos arquivos, sendo que na classe models.py, as duplicações são decorrentes da definição dos atributos e validações, e devem ser desconsideradas.

#### 1.1.2. Classes que precisão de atenção

![Imagem1](release1/imagem/gpa/classes_niveis_CB_iteracao3.png)


### 1.2. Colaboração dos membros

Os indicadores de colaboração dos membros pode ser visto no gráfico de [commits do github](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/graphs/contributors), ou é possível ver na planilha de [métricas](https://docs.google.com/spreadsheets/d/1PsqZxdYStxG3uZz5lAqHH5177M88flNq3TIN_qVXiMo/edit#gid=0786), no qual cada colaborador da equipe de desenvolvimento obteve uma taxa de contribuição e de colaboração no projeto.

![addrm](release1/imagem/ma/ad.png)

Para as porcentagens de colaboração, percebe-se que de acordo com a razão de contribuição, houveram muito mais casos em que os membros adicionaram linhas de código, ao invés de removê-las. Isto pode se explicar pelo fato de ser a primeira entrega e muitas funcionalidades novas foram implementadas, sem necessidade de remover as linhas.

|Membro de MDS|Razão de contribuição|Razão colaboração|
|-------------|---------------------|---------------------|
|Letícia|6,95|47,31|
|Rafael|1,00|120|
|Thiago Pereira|4,29|25,71|
|Ícaro Pires|1,29|83,56|
|Victor Leite|1,97|26,42|
|Varley Silva|0,94|264|
|Vinícius Bernardo|1,06|97,62|
|João Robson|1,95|30,50|

Com os valores apresentados é possível perceber que o padrão de commits na equipe foi distinta, no qual a média de colaboração em cada commit dos integrantes foi de 65,43 +/- 80,18. Isso demonstra a heteregenoidade durantes os commits.

Como ação de remediação, busca-se garantir que o desvio padrão diminua e a equipe se torne mais homogênea, tanto na quantidade de commits, quanto nas adições e deleções de linhas de código.

### 1.3. Garantia do funcionamento

A garantia do funcionamento do sistema foi definida por meio de 2 ferramentas, o **coveralls** e aplicação de [testes de validação](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Teste) de forma manual.

Para uma funcionalidade estar finalizada e validada, os testes autmatizados e/ou a aplicação dos testes manuais devem ser feitos para garantir que o software está com o comportamento esperado.

A execução dos testes manuais podem ser checadas no [Relatório de testes](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Relat%C3%B3rio-de-Testes). Segue abaixo a descrição das informações geradas pela ferramenta.

#### 1.3.1 Cobertura total do sistema.

Na imagem abaixo é possível notar que a cobertura total do sistema sofreu um incremento de 37.4% para 71.429% do total do sistema. Esse avanço é muito bom para dar segurança aos desenvolvedores nas próximas iterções com foco em refatoração.

![Imagem1](release1/imagem/coveralls/coveralls1.png)

#### 1.3.2 Cobertura individual por arquivos

Nas 3 imagens seguintes é possível checar a cobertura total de cada arquivo em específico.

![Imagem2](release1/imagem/coveralls/coveralls2.png)

![Imagem3](release1/imagem/coveralls/coveralls3.png)

![Imagem4](release1/imagem/coveralls/coveralls4.png)

#### 1.3.3 Histórico de builds

Nesta imagem é possível checar a cobertura de códico de acordo com o histórico de Builds (incrementos na branch 'devel') do Software.

![Imagem5](release1/imagem/coveralls/coveralls5.png)

Em resumo é possível perceber que  mais da metade da aplicação possui cobertura de testes automatizados, e as funcionalidades que ainda não possuem testes automatizados foram validadas de forma manual, como é possível notar no artefato de relatório de testes.

Mesmo com o objetivo de 90% de cobertura não sendo alcançado, os testes foram validados e a atividade de incrementar os testes afim de alcançar 90% de cobertura deve ser aplicada.

### 1.4 Maturidade de desenvolvimento

Como todos os casos de uso sofreram *merge* numa branch chamada de integrantions, todos as builds relativas a integração contínua não foram realizadas diretamente na devel. Por conta disso, houveram apenas 3 builds na branch devel em que todas passaram e nenhum merge na branch master. Como todas a branchs passaram, foram encontrados 0 erros na folha de estilo. Segue abaixo a imagem do resumo das builds

![Integração contínua](release1/imagem/deploys.png)

## 2. Conclusões

É possível concluir que a equipe esteve desenvolvendo suas atividades bem e aperfeiçoando os conhecimentos técnicos nas ferramentas disponíveis. As métricas de GPA se mostrou baixa, mas foi devido a problemas na criação de modelos que geraram bastantes duplicações de código. Em relação aos testes, houve um amadurecimento, mas não para toda a equipe pois nem todos os integrantes de MDS puderam executar os testes automatizados, entretanto foi realizado os testes manuais e garantido que o básico das funcionalidades estão em acordância com os requisitos estabelecidos.
