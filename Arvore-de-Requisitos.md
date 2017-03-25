Histórico de Revisão

| Data       | Versão | Modificação | Autor         |
|------------|--------|-------------|---------------|
| 16/03/2017 | 0.1    | Estruturando o documento     | Artur Bersan  |
| 16/03/2017 | 0.2    | Problema | Artur Bersan  |
| 17/03/2017 | 0.3    | Necessidade     | Artur Bersan  |
| 17/03/2017 | 0.4    | Imagem da matriz de Requisitos adicionada | Arthur Temporim |
| 18/03/2017 | 0.5    | Característica     | Artur Bersan  |
| 19/03/2017 | 0.6    | Adicionando Características, Requisitos Funcionais e Requisitos Não-Funcionais  | Matheus Miranda  |
| 20/03/2017 | 0.7    | Reestruturando o documento e adicionando características e necessidades     | Artur Bersan  |
| 20/03/2017 | 1.0    | Versão inicial dos requisitos finalizada | Arthur Temporim |
| 21/03/2017 | 1.1    | Lincando os tópicos | Artur Bersan |

## Sumário

1. [Problema](#1-problema)
2. [Necessidades](#2-necessidades)
3. [Características](#3-características)
4. [Requisitos do sistema](#4-requisitos-do-sistema)
5. [Matriz de rastreabilidade](#5-matriz-de-rastreabilidade)
6. [Caso de Uso]()

## 1. Problema

| ID    | O Problema é                                                                                              | Afeta             | Cujo Impacto é                                                                                                                                                                              | Uma boa Solução seria                                                |
|-------|-----------------------------------------------------------------------------------------------------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| PB 01 | A pouca visibilidade dos jogos produzidos pelos alunos da Universidade de Brasília em disciplinas disponibilizadas pela universidade.  | Os desenvolvedores dos jogos, seus possíveis clientes ou jogadores e futuros contribuintes para os softwares em questão. | O não reconhecimento pelos trabalhos realizados nessas disciplinas, a não utilização e conhecimento dos jogos produzidos e o difícil acesso para futuros contribuidores para a continuidade dos softwares. | Uma plataforma de disponibilização dos jogos |


## 2. Necessidades

| ID     | Necessidade                                                            | Solução atual                                                                    | Solução proposta                                                   |
|--------|------------------------------------------------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------|
| NE 01 | Disponibilizar os jogos desenvolvidos pelos alunos da UnB para uso do público geral.| O possível cliente deve procurar pelo repositório do jogo, fazer o download e compilar o código, e caso haja dependências, ele deve resolvê-las. | Empacotar os jogos para as mais diversas plataformas (windows, .rpm, .deb e etc) e disponibilizar esses jogos em uma plataforma. |
| NE 02 | Recuperar os jogos desenvolvidos pelos alunos da UnB e fornecé-los como base de estudos ou projetos para contribuição. | O possível aluno/contribuidor raramente sabe da existência desses projetos. | Disponibilizar os jogos com um fácil acesso ao repositório e contato com o desenvolvedor. |
| NE 03 | Divulgar os jogos desenvolvidos pelos alunos da UnB.  | Não existe divulgação.  | Disponibilizar uma breve descrição dos jogos e um vídeo na plataforma.
| NE 04 | Reportar novos bugs encontrados pelos usuários.  | O usuário entra em contato com o e-mail do desenvolvedor e reporta o bug encontrado.  | O usuário reportaria o bug na plataforma e já seria mapeado como issue.
| NE 05 | Disponibilizar dados sobre a plataforma e permitir um gerenciamento de conteúdos pelo administrador do sistema.  | Não há disponibilização desses dados.  | O sistema disponibilizará uma API e permitirá que o sistema seja gerenciado pelo administrador do sistema.
| NE 06 | Ter confiabilidade nos arquivos fornecidos para download, garantido que não existem virus, malwares ou qualquer software malicioso que  possa danificar o computador dos usuários. | Não se aplica. | Utilização de Softwares de Terceiros para aplicação de verificação antes de cada pedido de Download.
| NE 07 | Permitir acesso de usuários avançados diretamente aos dados (por meio de uma API). | Não se aplica. | Configurar uma API capaz de fornecer acesso há usuários sem a necessidades de acessar o sistema por meio de um browser.

## 3. Características

| ID       | Característica                                                                                                                     |
|----------|------------------------------------------------------------------------------------------------------------------------------------|
| CA 01 | O sistema deve disponibilizar instaladores dos jogos para todas as principais distribuições |
| CA 02 | O sistema deve disponibilizar arquivos de mídia que deem visibilidade para o jogo |
| CA 03 | O sistema deve disponibilizar uma área de postagem de notícias e avisos |
| CA 04 | O sistema deve disponibilizar uma área para gerenciamento das notícias |
| CA 05 | O sistema deve disponibilizar áreas para que os usuários reportem erros e falhas encontrados nos jogos |
| CA 06 | O sistema deve disponibilizar uma área para gerenciamento do portifólio virtual de jogos |
| CA 07 | O sistema deve disponibilizar estatísticas dos jogos |
| CA 08 | O sistema deve garantir que os arquivos sejam verificados por um detector de ameaças, antes de serem baixados |
| CA 09 | O sistema deve disponibilizar uma API |

## 4. Requisitos do sistema

## 4.1. Requisitos Funcionais

| ID    | Requisito Funcional |
|-------|-----------------------------------------------------------------------|
| RF 01 | Os usuários devem conseguir visualizar diversas informações dos jogos |
| RF 02 | Os usuários devem conseguir facilmente baixar e instalar jogos, através de seus instaladores |
| RF 03 | Os usuários devem conseguir avaliar os jogos |
| RF 04 | Os usuários devem conseguir deixar comentários a respeito dos jogos |
| RF 05 | O administrador deve conseguir adicionar jogos no portifólio de jogos disponíveis na aplicação |
| RF 06 | Os usuários devem conseguir buscar por jogos na plataforma |
| RF 07 | Os usuários devem conseguir reportar bugs e falhas encontrados nos jogos |
| RF 08 | O administrador deve conseguir adicionar notícias |
| RF 09 | Os usuários devem conseguir compartilhar informações a respeito dos jogos em suas redes sociais |

## 4.2. Requisitos Não-Funcionais
| ID    | Requisito Não-Funcional |
|-------|-------------------------------|
| RNF 01 | O sistema deve ser responsivo |
| RNF 02 | Os instaladores dos jogos baixados devem ser seguros e não conter vírus ou outras ameaças |

## 5. Matriz de Rastreabilidade
![EAPV1.0](imagem/matriz_de_requisitos.png)
