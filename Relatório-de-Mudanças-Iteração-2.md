## Histórico de atualização

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|04/04/2017|1.0|Identificação de mudança de caso de uso|Marcelo Ferreira|
|05/04/2017|1.0|Identificação de mudança na utilização do React, mudança nas atividades de especificação da iteração 3 e mudança na Arquitetura a ser entregue na release 1|Matheus Miranda|

## Relatório de mudanças da Iteração 2

## 1 - Fragmentação de Caso de Uso

| | |
|--|---|
|Data||
|**Requerente da mudança**|Equipe de MDS e equipe de GPP|
|**Responsável pela análise**|Marcelo Ferreira|
|**Motivo**|O caso de uso incluia um grande número de funcionalidades fazendo com que a complexidade de implementação ficasse alta dificultando que várias pessoas desenvolvessem o mesmo caso de uso.|
|**Impactos principais**|O impacto ocorrerá somente no nível de caso de uso de forma que serão extraídos outros 3 casos de uso de um deles.<br> **O gerenciar jogos tornou-se**: Gerenciar jogo; Manter categoria; Manter mídias; Gerenciar pacotes;|
|**Ações necessárias para mudança**|O caso de uso serão estraídos os seguintes atributos de acordo com as Regras de negócio do UC02 e adicionados em um novo caso de uso:<ul><li>Manter categoria: <ul><li>Categoria; </li><li>Prêmios;</li></ul> </li><li> Manter Mídias: <ul><li>Imagens para download;</li> <li>Vídeos para download;</li> <li>Trilha sonora para download;</li> <li>Imagens; </li><li> Vídeos;</li></ul> </li><li> Gerenciar pacotes: <ul><li>Sistema Operacional dos pacotes;</li> <li> Pacotes;</li></ul> </li></ul> Após extrair estes casos de uso, deve-se especificar cada um deles|
|**Tempo estimado**|20h|
|**Custo estimado**||
|**Prioridade**|urgente|

## 2 - Mudança na utilização de React como um app Django

| | |
|--|---|
|Data||
|**Requerente da mudança**|Equipe de MDS e equipe de GPP|
|**Responsável pela análise**|Equipe de GPP|
|**Motivo**|A equipe havia planejado utilizar o React como uma biblioteca, e utilizá-lo como um app Django substituindo os templates padrão. Porém devido há várias atualizações, o React deixou de se comportar como uma lib específica e agora se caracteriza como um WebApp, logo, para nós não seria possível utilizá-lo como um app Django e caso sua utilização fosse mantida seria necessário utilizar um servidor node para prover suas páginas. |
|**Impactos principais**|O impacto será principalmente no planejamento do tempo, uma vez que a primeira sprint da segunda release precisará ser destinada a substituir os templates Django pelo framework Javascript ou Integrar o React com a plataforma, porém utilizando um servidor NodeJS para tal;|
|**Ações necessárias para mudança**|Definir qual será o framework a ser utilizado durante a implementação do frontend do sistema na segunda parte do projeto na disciplina e implementar na sprint 0 da segunda fase do projeto a solução arquitetural que for definida;|
|**Tempo estimado**|30h|
|**Custo estimado**||
|**Prioridade**|urgente|

## 3 - Alteração das atividades de especificação da iteração 3

| | |
|--|---|
|Data||
|**Requerente da mudança**|Equipe de GPP|
|**Responsável pela análise**|Equipe de GPP|
|**Motivo**|Segundo o estado do Cronograma anterior a esta mudança, na iteração 3 do projeto seriam destinados 5 dias do esforço das equipes de GPP e MDS para priorização e especificação dos Casos de Uso a serem implementados na iteração 3. Porém, caso o planejamento seguisse desta forma, a equipe de MDS teria apenas 7 dias para implementação dos Casos de Uso priorizados; |
|**Impactos principais**|O impacto será principalmente no planejamento do tempo, uma vez que as equipes ganharão 5 dias à mais para focar na implementação dos Casos de Uso do projeto;|
|**Ações necessárias para mudança**|Os Casos de Uso que serão implementados na Iteração 3 foram então priorizados e especificados durante a iteração 2, durante o período de execução da mesma macroatividade onde foram priorizados e especificados os Casos de Uso implementados na Iteração 2;|
|**Tempo estimado**|12h|
|**Custo estimado**||
|**Prioridade**|média|

## 4 - Mudança na arquitetura a ser entregue na release 1

| | |
|--|---|
|Data||
|**Requerente da mudança**|Equipe de GPP|
|**Responsável pela análise**|Equipe de GPP e equipe de MDS|
|**Motivo**|Como retratado na mudança 2 deste documento, devido ao equívoco por parte da equipe no momento de consolidação da arquitetura, foi definido então que para a primeira entrega na release 1 seriam utilizados os templates padrão do Django para implementação do frontend do sistema, ao invés de utilizar algum framework Javascript para tal;|
|**Impactos principais**|O impacto será principalmente no planejamento do tempo e do esforço empregados, uma vez que as equipes terão o trabalho de adaptar o frontend para o framework escolhido, durante a iteração 0 da segunda fase do projeto;|
|**Ações necessárias para mudança**|Estudar e escolher framework a ser utlizado na disciplina e adaptar os templates Django com a utilização da ferramenta escolhida;|
|**Tempo estimado**|35h|
|**Custo estimado**||
|**Prioridade**|urgente|

## 5 Mudança na divisão das frentes de trabalho(Definição da frente de prototipação)

| | |
|--|---|
|Data||
|**Requerente da mudança**|Equipe de GPP|
|**Responsável pela análise**|Equipe de GPP e equipe de MDS|
|**Motivo**|Uma vez que os protótipos entregues pelos artistas foram classificados como insuficientes no atendimento das nossas demandas, foi necessário então alocar esforços da equipe de desenvolvimento para criar uma identidade visual para a plataforma e desenvolver os protótipos de alta fidelidade utilizados para validação do design com o cliente;|
|**Impactos principais**|O impacto será principalmente no planejamento do tempo e da qualidade empregados, uma vez que 2 dos membros da equipe precisarão ser alocados para realização das tarefas de prototipação e validação com o cliente;|
|**Ações necessárias para mudança**|Estudar ferramentas de prototipação a serem utilizadas, estudar identidades visuais de outras plataformas de jogos e prototipar telas principais do sistema;|
|**Tempo estimado**|14h|
|**Custo estimado**||
|**Prioridade**|Alta|
