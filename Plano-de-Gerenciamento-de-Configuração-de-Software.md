## Histórico de modificações

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|21/03/2017|1.0|Adicionando tópicos de Introdução e Ferramentas|Matheus Miranda|
|23/03/2017|1.1|Melhorando tópicos de Ferramentas, adicionando gerenciamento do controle de versão e do repositório|Matheus Miranda|

## Introdução

Neste documento será descritos o planejamento dos principais itens relevantes em relação á Gerência de Configuração do Projeto. Objetiva-se por meio deste definiar as políticas de configuração que serão utilzadas ao longo desenvolvimento e manutenção do projeto.

## Ferramentas

### Chef + Chake + Vagrant + Virtual Box

Para configuração automatizada do ambiente de desenvolvimento foram utilizadas três ferramentas em conjunto, sendo elas: Chef, Chake e Vagrant.
Foi construído um 'cookbook' chef com algumas receitas para configuração direta do ambiente. Essas receitas quando executadas realizam a instalação e condiguração de um ambiente de desenvolvimento Python, com utilização do VirtualEnv. Além disso, as receitas configuram nas máquinas os pacotes e arquivos necessários para utilização do Django e Django-rest. Por fim, as receitas chef instalam o Posgres e preparam a máquina para sua utilização como base de dados principal.

Uma vez que, para configuração das ferramentas acima citadas é necessário a intalação de diversos pacotes e dependências, é interessante que os desenvolvedores consigam utilizar, para desenvolvimento, um ambiente à parte que não comprometa e nem polua a integridade dos sistemas dos membros do time. Sendo assim, são utilizadas para desenvolvimento máquinas virtuais gerenciadas através do Vagrant, utilizando para tal o Virtual Box.

A criação das máquinas virtuais utilizando o Vagrant é bastante simples e demanda apenas uma linha de comando, já que o arquivo de configuração do Vagrant já está editado com as devidas configurações. Com a máquina virtual criada e 'rodando', é utilizado o Chake para execução das receitas 'remotamente' dentro da VM. O Chake funciona exatamente como uma abstração do ChefServer e permite que receitas possam ser executadas em hosts remotamente, bastando para tal, apenas realizar as corretas configurações deste.

### Travis CI

A ferramenta web **Travis CI** será utilizada no projeto para integração contínua nos repositórios do Github, e será configurada na branc <i>devel</i> do repositório <i>fork</i> de desenvolvimento.

### Git / GitHub

O Git será a ferramenta utilizada para controle de versões e gerenciamento do trabalho colaborativo no projeto.
Para hospedagem do código fonte, documentações e outros itens do projeto será utilizado um repositório no Github.

#### Política de Commits

Os commits realizados no repositório do projeto deverão seguir o padrão definido abaixo:
- Mensagem do commit em inglês, com verbo no infinitivo indicando o propósito do commit.
- Ao commitar utilizar-se da linha de comando $git commit -s

#### Política de Branches

###### Gerenciamento de repositórios

Serão mantidos dois repositórios: O Repositório oficial e o Repositório <i>fork</i> criado a partir do oficial.

A branch <i>devel</i> do repositório <i>fork</i> será sempre atualizada a partir da branch master do repositório <i>fork</i>. As branchs de desenvolvimento das funcionalidades deverão ser criadas sempre a partir da branch <i>devel</i> do repositório <i>fork</i>. Uma vez que as funcionalidades estejam concluídas deve ser aberto o Pull Request para a branch <i>devel</i> do repositório fork.

A integração contínua será configurada na branch <i>devel</i> do repositório <i>fork</i>, e os Pull Requests só seram integrados à elas uma vez que as <i>builds</i> estejam passando.

Nos pontos de entrega, será aberto um Pull Request da branch <i>devel</i> para a branch <i>devel</i> do repositório oficial. Após isso, será aberto outro Pull Request da branch <i>devel</i> do repositório oficial para a master do repositório oficial. Desta forma visa-se garantir a estabilidade da branch master do repositório oficial, que será utilizada para deploy da aplicação.

A branch master do repositório <i>fork</i> será atualizada a partir da branch master do repositório oficial.

###### Utilização das Branches

Sempre que uma equipe de desenvolvimento for começar a trabalhar em algum Caso de Uso ou História de Usuário, deve-se criar a branch a partir da master, com o padrão definido abaixo:

Padrão para Casos de Uso:
- Nome da branch iniciada com UCX, onde X é o número de identificação do Caso de Uso. Em seguida o nome do Caso de Uso, com palavras em minúsculo e separadas por underline.
- Ex: UC10_buscar_jogo

Padrão para Histórias de Usuário:
- Nome da branch iniciada com USX, onde X é o número de identificação da História de Usuário. Em seguida o nome da História de Usuário, com palavras em minúsculo e separadas por underline. Para Histórias Técnicas deve-se aplicar o mesmo padrão, porém substituindo USX por TSX, sendo X o número de identificação da História Técnica.

- Ex: US10_avaliar_jogo
- Ex: TS3_refatorar_classe_jogo

###### Política de aprovação

Para que o Pull Request das funcionalidades seja devidamente aceito, esta deve estar devidamente testada e conforme os padrões de commit e estilo de código. Além disso, a <i>build</i> da Integração Contínua deve estar "passando" para tal funcionalidade.

### Uso das issues

Durante a segunda release, deverão ser utilizadas issues para mapear as demandas das Histórias de Usuário, de modo que cada issue deve ser identificada com <i>labels</i> que facilitem o seu mapeamento com as Histórias. Haverão <i>labels</i> para cada história desenvolvida, e além destas haverão as seguintes label padrão:

- Bug;
- Documentation;
- Software configuration Management;
- Extras;

Desta forma, por exemplo, caso uma issue esteja mapeando um bug relacionado à História **Inserir Jogo**, deve adicionar à ela as tags **bug** e **Inserir Jogo**.
