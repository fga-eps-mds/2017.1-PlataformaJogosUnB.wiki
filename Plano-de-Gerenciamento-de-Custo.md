| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 23/03/2017 | 0.1    | Estruturando o gerenciamento de custos    | Artur Bersan  |
| 28/03/2017 | 0.1    | Definindo as saídas e refinando as entradas    | Artur Bersan  |
| 28/03/2017 | 1.0    | Modularizando o documento    | Artur Bersan  |
| 01/04/2017 | 1.1    | Refatorando treinamentos e recursos humanos    | Artur Bersan  |
| 09/04/2017 | 1.2    | Refatorando calculo de reserva    | Artur Bersan  |

## Sumário
1. [Entradas](#1-entradas)
2. [Saídas](#2-sa%C3%ADdas)

## 1 Entradas
Essa seção irá definir como todas as entradas serão analisadas para definir os custos do projeto.

### 1.1 Linha de base do escopo
Com base nos dados do projeto definido pelos [requisitos](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Requisitos) e nos detalhes da [EAP](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Estrutura-Analitica-do-Projeto) será estimado o escopo geral do projeto.

#### Levantamento de Requisitos
As técnicas utilizadas para definir como será estimado o custo de levantamento de requisitos será no tópico [1.4](#14-t%C3%A9cnicas-mais-utilizadas).

#### Estimativa de implementação
Para a analise do custo do escopo do projeto, será utilizado a técnica `opinião especializada` que irá tomar como base projetos anteriores descritos na disciplina para ter a projeção da quantidade de horas gastas para as funcionalidades em geral junto com a `estimativas de três pontos` que ajudará a dar precisão à estimativa. O peso para a estimativa de 3 pontos será de:

`Mais provável (cM) = 3`

`Otimista (cO) = 1`

`Pessimista (cP) = 2`

Calculo final:

`((cM*3) + c0 + (cP*2)) / 5 `

### 1.2 Linha de base do cronograma
Essa seção será pra definir quando cada custo irá ocorrer no projeto.

### 1.3 Fatores ambientais do projeto e da equipe
Essa seção irá tratar de todos os fatores relacionados a qualidade técnica dos envolvidos e recursos humanos do projeto.

#### Treinamentos
As técnicas utilizadas para definir como será estimado o custo do treinamento será no tópico [1.4](#14-t%C3%A9cnicas-mais-utilizadas).

#### Recursos humanos
O preço da mão de obra gasta no projeto será calculada com base no custo anual de cada aluno da UnB e feito uma relação entre a quantidade de crédito necessário para se terminar o curso e a quantidade de horas gasta por crédito em aula. 

### 1.4 Técnicas mais utilizadas
Essa seção será para estimar o custo da implementação, da definição de arquitetura, levantamento de requisitos e gerenciamento.

As técnicas utilizadas para estimar o custo total serão a estimativa paramétrica representada pela coleta de horas trabalhadas, Bottom-Up representada pelo cálculo do custo de pacotes individuais de atividades para que possa ser somado e calculado o componente maior de trabalho(treinamentos ou implementação ou definição de arquitetura ou levantamento de requisitos ou gerenciamento), utilizando um software de gerenciamento de projetos(planilhas)para o recolhimento de horas.

### 1.5 Informações gerais
Essa seção irá definir os gastos gerais do projeto. Será analisado o preço por se adquirir um computador pessoal com configurações necessárias para desenvolver o projeto e gastos com transporte. Gasto com rede de internet e a hospedagem do projeto em um servidor não serão analisadas por serem gastos que serão disponibilizados pela UnB e a infra do Lappis.

### 1.6 Estimativa de custo de riscos
Para definir como estimar os custos gerados através dos riscos do projeto será utilizado a técnica `análise de reservas`. Essa técnica irá ter como arquivo de entrada o documento [riscos do projeto](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Riscos) avaliando como os esses riscos podem afetar o orçamento final do projeto caso eles aconteçam para que esse orçamento tenha uma reserva de prevenção de riscos. O calculo da estimativa será realizado segundo a menor porcentagem definida no [plano de gerenciamento de riscos](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Riscos), seguindo a formula a seguir:

`quantificação da probabilidade*tempo ou recurso para recuperar o risco ocorrido`

#### Tendo como um exemplo um risco com os seguintes dados:

quantificação da probabilidade: `baixa`

tempo ou recurso para recuperar o risco ocorrido: `30 horas de trabalho`

##### Resultado:

`0.2*(30*15.3) = 91,8`

## 2 Saídas
Essa secção irá definir como as entradas serão analisadas para ser definido o custo final do projeto.
### 2.1 Unidades de medidas

| Recurso | Unidade de Medida | Cálculo | Precisão
|:---:|:---:|:---:|:---:|
| Integrante da Equipe de Desenvolvimento | Reais (R$) | (Tempo de Trabalho) x (Preço do Tempo de Trabalho) | Para horas de trabalho quebradas como 12:55 ou 12:03 será arredondado para acima os minutos maiores ou igual a 30 e para baixo em outros casos|
| Integrante da Equipe de Gerência | Reais (R$) | (Tempo de Trabalho) x (Preço do Tempo de Trabalho) | Para horas de trabalho quebradas como 12:55 ou 12:03 será arredondado para acima os minutos maiores ou igual a 30 e para baixo em outros casos |

### 2.2 Nível de exatidão
Para horas de trabalhos já trabalhadas, a exatidão dependerá do correto preenchimento da planilhas de horas da equipe, já para horas de trabalho prevista, dependerá da correta exatidão por parte da equipe em estimar as horas gastas para desenvolver cada funcionalidade.
