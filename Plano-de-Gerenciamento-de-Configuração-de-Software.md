## Histórico de modificações

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|21/03/2017|1.0|Adicionando tópicos de Introdução e Ferramentas|Matheus Miranda|

## Ferramentas

### Git / GitHub

O Git será a ferramenta utilizada para controle de versões e gerenciamento do trabalho colaborativo no projeto.
Para hospedagem do código fonte, documentações e outros itens do projeto será utilizado um repositório no Github.

#### Política de Commits

Os commits realizados no repositório do projeto deverão seguir o padrão definido abaixo:
- Mensagem do commit em inglês, com verbo no infinitivo indicando o propósito do commit.
- Utilizar-se da linha de comando $git commit -s

#### Política de Branchs

Sempre que uma equipe de desenvolvimento for começar a trabalhar em algum Caso de Uso ou História de Usuário, deve-se criar a branch a partir da master, com o padrão definido abaixo:

Padrão para Casos de Uso:
- Nome da branch iniciada com UCX, onde X é o número de identificação do Caso de Uso. Em seguida o nome do Caso de Uso, com palavras em minúsculo e separadas por underline.

Ex: UC10_buscar_jogo

Padrão para Histórias de Usuário:
- Nome da branch iniciada com USX, onde X é o número de identificação da História de Usuário. Em seguida o nome da História de Usuário, com palavras em minúsculo e separadas por underline. Para Histórias Técnicas deve-se aplicar o mesmo padrão, porém substituindo USX por TSX, sendo X o número de identificação da História Técnica.

Ex: US10_avaliar_jogo
Ex: TS3_refatorar_classe_jogo

### Chef + Chake + Vagrant + Virtual Box

Para configuração automatizada do ambiente de desenvolvimento foram utilizadas três ferramentas em conjunto, sendo elas: Chef, Chake e Vagrant.
Foi construído um 'cookbook' chef com algumas receitas para configuração direta do ambiente. Essas receitas quando executadas realizam a instalação e condiguração de um ambiente de desenvolvimento Python, com utilização do VirtualEnv. Além disso, as receitas configuram nas máquinas os pacotes e arquivos necessários para utilização do Django e Django-rest. Por fim, as receitas chef instalam o Posgres e preparam a máquina para sua utilização como base de dados principal.

Uma vez que, para configuração das ferramentas acima citadas é necessário a intalação de diversos pacotes e dependências, é interessante que os desenvolvedores consigam utilizar, para desenvolvimento, um ambiente à parte que não comprometa e nem polua a integridade dos sistemas dos membros do time. Sendo assim, são utilizadas para desenvolvimento máquinas virtuais gerenciadas através do Vagrant, utilizando para tal o Virtual Box.

A criação das máquinas virtuais utilizando o Vagrant é bastante simples e demanda apenas uma linha de comando, já que o arquivo de configuração do Vagrant já está editado com as devidas configurações. Com a máquina virtual criada e 'rodando', é utilizado o Chake para execução das receitas 'remotamente' dentro da VM. O Chake funciona exatamente como uma abstração do ChefServer e permite que receitas possam ser executadas em hosts remotamente, bastando para tal, apenas realizar as corretas configurações deste.
