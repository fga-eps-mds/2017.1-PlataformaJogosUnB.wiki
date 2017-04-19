| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 19/04/2017 | 1.0    | Estruturando o gerenciamento de estimativa de custo | Arthur, Artur, Eduardo, Marcelo, Matheus |
| 19/04/2017 | 1.1    | Descrição da garantia do funcionamento adicionada | Arthur Temporim |

## Sumário

1. [Introdução](#33---introdução)
1. [Indicadores](#33---indicadores)
    1. [GPA](#331---gpa)
    1. [Colaboração dos membros](#332---colaboração-do-membro)
    1. [Garantia do funcionamento](#333---garantia-do-funcionamento)
    1. [Maturidade de desenvolvimento](#334---maturidade-de-desenvolvimento)
1. [Conclusões](#33---conclusões)

## 1. Introdução

Este documento contém a interpretação dos métricas e indicadores definidos anteriormente com a metodologia PSM.

Segue abaixo a interpretação de cada indicador.

## 1. Indicadores

### 1.1. GPA
O GPA geral do projeto foi medido de acordo com a imagem a seguir:
 
![Imagem1](imagem/code_climate_iteracao3.png)

De acordo com o apresentado na imagem, e o que foi definido no [Plano de Gerenciamento de Qualidade](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Pratical-Software-Measurement), o código apresentado possui uma qualidade péssima, ou seja, há necessidade urgente de refatoração de código na segunda release.

#### 1.1.1. Classes críticas

![Imagem1](imagem/gpa/classes_nivel_D_iteracao3.png)

Os maior problema apresentado, é a quantidade de duplicação de código dos arquivos, sendo que na classe models.py, as duplicações são decorrentes da definição dos atributos e validações, e devem ser desconsideradas.

#### 1.1.2. Classes que precisão de atenção

![Imagem1](imagem/gpa/classes_niveis_CB_iteracao3.png)


### 1.2. Colaboração dos membros

### 1.3. Garantia do funcionamento

A garantia do funcionamento do sistema foi definida por meio de 2 ferramentas, o **coveralls** e aplicação de [testes de validação](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Especifica%C3%A7%C3%A3o-de-Casos-de-Teste) de forma manual.

Para uma funcionalidade estar finalizada e validada, os testes autmatizados e/ou a aplicação dos testes manuais devem ser feitos para garantir que o software está com o comportamento esperado.

A execução dos testes manuais podem ser checadas no [Relatório de testes](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Relat%C3%B3rio-de-Testes). Segue abaixo a descrição das informações geradas pela ferramenta.

#### 1.3.1 Cobertura total do sistema.

Na imagem abaixo é possível notar que a cobertura total do sistema sofreu um incremento de 37.4% para 71.429% do total do sistema. Esse avanço é muito bom para dar segurança aos desenvolvedores nas próximas iterções com foco em refatoração.

![Imagem1](imagem/coveralls/coveralls1.png)

#### 1.3.2 Cobertura individual por arquivos

Nas 3 imagens seguintes é possível checar a cobertura total de cada arquivo em específico.

![Imagem2](imagem/coveralls/coveralls2.png)

![Imagem3](imagem/coveralls/coveralls3.png)

![Imagem4](imagem/coveralls/coveralls4.png)

#### 1.3.3 Histórico de builds

Nesta imagem é possível checar a cobertura de códico de acordo com o histórico de Builds (incrementos na branch 'devel') do Software.

![Imagem5](imagem/coveralls/coveralls5.png)

Em resumo é possível perceber que  mais da metade da aplicação possui cobertura de testes automatizados, e as funcionalidades que ainda não possuem testes automatizados foram validadas de forma manual, como é possível notar no artefato de relatório de testes.

Mesmo com o objetivo de 90% de cobertura não sendo alcançado, os testes foram validados e a atividade de incrementar os testes afim de alcançar 90% de cobertura deve ser aplicada.

### 1.4 Maturidade de desenvolvimento

Como todos os casos de uso sofreram *merge* numa branch chamada de integrantions, todos as builds relativas a integração contínua não foram realizadas diretamente na devel. Por conta disso, houveram apenas 3 builds na branch devel em que todas passaram e nenhum merge na branch master. Como todas a branchs passaram, foram encontrados 0 erros na folha de estilo. Segue abaixo a imagem do resumo das builds

![Integração contínua](imagem/deploys.png)

## Conclusões

É possível notar que

