## Sumário

1. [Planejamento da release](#1---planejamento-da-release)
1. [Definição de pronto](#2---definição-de-pronto)
1. [Requisitos do projeto](#3---requisitos-do-projeto)
    1. [Epics](#31---epics)
    1. [User Histories](#32---user-histories)
    1. [Issues](#33---issues)
1. [Quadro de conhecimento inicial](#4---quadro-de-conhecimento-inicial)

## 1 - Planejamento da release

Teremos no total 6 sprints. Começando a primeira dia 29/04 e finalizando a última no dia 20/06.

Para cada sprint foi definida uma *milestone*. Uma história que não tenha sido concluída no tempo planejado, será adicionada a *milestone* em que ela for concluida. Dessa forma, as milestones terão apenas histórias concluidas, não servindo como *burndown* das *sprints*.

|Sprint|Início|Fim|Milestone|
|:-----|:-----:|:-:|--------|
|0|29/04|06/05|[0](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/milestone/1?closed=1)|
|1|06/05|16/05|[1](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/milestone/2?closed=1)|
|2|16/05|23/05|[2](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/milestone/3?closed=1)|
|3|23/05|30/05|[3](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/milestone/4?closed=1)|
|4|30/05|06/06|[4](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/milestone/5?closed=1)|
|5|06/06|13/06|[5](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/milestone/6?closed=1)|
|6|13/06|20/06|[6](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/milestone/7?closed=1)|

## 2 - Definição de pronto

Uma história de usuário está aceita quando as seguintes atividades forem finalizadas:

| Atividade | Validação |
|-----------|-----------|
| Critérios de Aceitação | Todos os critérios de aceitação definidos pelo P.O devem ser implementados |
| Cobertura de código | A funcionalidade implementada não deve reduzir a cobertura de testes abaixo de 90%. Ela deve ser testada de maneira a sempre garantir essa porcentagem mínima de cobertura de testes do código. |
| Build | A build do projeto realizada pela ferramenta de integração contínua deve estar com o estado **passando**. |
| Issues do CodeClimate | Não deve-se adicionar mais do que 4 issues no Code Climate. Se o GPA for reduzido para valor menor do que 3.5, o código não deve ser aceito de acordo com o [indicador](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Pratical-Software-Measurement#331---gpa). |

> Caso alguma das atividades definidas pela equipe não seja finalizada, uma justificativa deve ser feita para efetuar a validação da História de Usuário.

## 3 - Requisitos do projeto

Seguiremos a seguinte estrutura de Épicos e Histórias de usuário para representar as funcionalidades. Serão usados marcos temporais para cada sprint. E as issues serão utilizadas como ferramentas para reporte de defeitos e melhorias.

### 3.1 - Epicos

* E01 Estatísticas
* E02 Visualizar Jogos

### 3.2 - Histórias de Usuário(User Stories)

* US01 - Eu como administrador preciso que o tamanho do pacote seja limitado, para manter um controle melhor dos recursos.
* US02 - Eu como administrador gostaria de selecionar várias imagens de uma vez só, para poder facilitar o cadastro dos jogos.
* US03 - Eu como administrador preciso que as extensões dos arquivos enviados sejam validadas, para garantir o funcionamento correto da plataforma.
* US04 - Eu como administrador preciso que uma imagem de capa seja enviada para cada jogo para o layout da plataforma não ser comprometido.
* US05 - Eu como administrador preciso que a mídia seja apagada do banco quando seu objeto for apagado, para evitar dados indesejados no sistema.

## 3.3 - Histórias Técnicas(Tecnical Stories)

* TS01 - Eu como desenvolvedor preciso que o código das views e das models sejam refatorados, para melhorar a manutenibilidade e eficiência da plataforma.
* TS02 - Eu como desenvolvedor preciso gerar uma nova secret key e ocultá-la, para poder garantir que a aplicação funcione corretamente.
* TS03 - Eu como desenvolvedor desejo criar e configurar um repositório específico para o front-end do projeto, para que o projeto se torne mais organizado.
* TS04 - Eu como desenvolvedor desejo serializar as mídias, para que sejam providas e consumidas pela API da plataforma.
* TS05 - Eu como desenvolvedor quero integrar o React com minha aplicação Django, para consumir os dados desta e exibi-los.

## 4 - Quadro de conhecimento inicial

Este quadro é a *baseline* da equipe em relação ao conhecimento adquirido pelos membros após a release 1.

![ConhecimentoR1](release1/imagem/conhecimento/conhecimento4.png)
