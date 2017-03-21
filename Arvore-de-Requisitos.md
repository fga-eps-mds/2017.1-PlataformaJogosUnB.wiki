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
| NE 1.1 | Disponibilizar os jogos desenvolvidos pelos alunos da UnB para uso do público geral.| O possível cliente deve procurar pelo repositório do jogo, fazer o download e compilar o código, e caso haja dependências, ele deve resolvê-las. | Empacotar os jogos para as mais diversas plataformas (windows, .rpm, .deb e etc) e disponibilizar esses jogos em uma plataforma. |
| NE 1.2 | Recuperar os jogos desenvolvidos pelos alunos da UnB e fornecé-los como base de estudos ou projetos para contribuição. | O possível aluno/contribuidor raramente sabe da existência desses projetos. | Disponibilizar os jogos com um fácil acesso ao repositório e contato com o desenvolvedor. |
| NE 1.3 | Divulgar os jogos desenvolvidos pelos alunos da UnB.  | Não existe divulgação.  | Disponibilizar uma breve descrição dos jogos e um vídeo na plataforma.
| NE 1.4 | Reportar novos bugs encontrados pelos usuários.  | O usuário entra em contato com o e-mail do desenvolvedor e reporta o bug encontrado.  | O usuário reportaria o bug na plataforma e já seria mapeado como issue.
| NE 1.5 | Disponibilizar dados sobre a plataforma e permitir um gerenciamento de conteúdos pelo administrador do sistema.  | Não há disponibilização desses dados.  | O sistema disponibilizará uma API e permitirá que o sistema seja gerenciado pelo administrador do sistema.
| NE 1.6 | Ter confiabilidade nos arquipos fornecidos para download, garantido que não existem virus, malwares ou qualquer software malicioso que  possa danificar o computador dos usuários. | Não se aplica. | Utilização de Softwares de Terceiros para aplicação de verificação antes de cada pedido de Download.
| NE 1.7 | Permitir acesso de usuários avançados diretamente aos dados (por meio de uma API). | Não se aplica. | Configurar uma API capaz de fornecer acesso há usuários sem a necessidades de acessar o sistema por meio de um browser.

## 3. Características

| ID       | Característica                                                                                                                     |
|----------|------------------------------------------------------------------------------------------------------------------------------------|
| CA 1.1.1 | O sistema deve disponibilizar instaladores dos jogos para todas as principais distribuições |
| CA 1.2.1 | O sistema deve disponibilizar arquivos de mídia que deem visibilidade para o jogo |
| CA 1.3.1 | O sistema deve disponibilizar uma área de postagem de notícias e avisos |
| CA 1.3.2 | O sistema deve disponibilizar uma área para gerenciamento das notícias |
| CA 1.4.1 | O sistema deve disponibilizar áreas para que os usuários reportem erros e falhas encontrados nos jogos |
| CA 1.5.1 | O sistema deve disponibilizar uma área para gerenciamento do porrifólio virtual de jogos |
| CA 1.5.2 | O sistema deve disponibilizar estatísticas dos jogos |
| CA 1.6.1 | O sistema deve garantir que os arquivos sejam verificados por um detector de ameaças, antes de serem baixados |
| CA 1.7.1 | O sistema deve disponibilizar uma API |

## 4. Requisitos do sistema

## 4.1. Requisitos Funcionais

| ID    | Requisito Funcional |
|-------|-----------------------------------------------------------------------|
| RF 1 | Os usuários devem conseguir visualizar diversas informações dos jogos |
| RF 2 | Os usuários devem conseguir facilmente baixar e instalar jogos, através de seus instaladores |
| RF 3 | Os usuários devem conseguir avaliar os jogos |
| RF 4 | Os usuários devem conseguir deixar comentários a respeito dos jogos |
| RF 5 | O administrador deve conseguir adicionar jogos no portifólio de jogos disponíveis na aplicação |
| RF 6 | Os usuários devem conseguir buscar por jogos na plataforma |
| RF 7 | Os usuários devem conseguir reportar bugs e falhas encontrados nos jogos |
| RF 8 | O administrador deve conseguir adicionar notícias |
| RF 9 | Os usuários devem conseguir compartilhar informações a respeito dos jogos em suas redes sociais |

## 4.2. Requisitos Não-Funcionais
| ID    | Requisito Não-Funcional |
|-------|-------------------------------|
| RNF 1 | O sistema deve ser responsivo |
| RNF 2 | Os instaladores dos jogos baixados devem ser seguros e não conter vírus ou outras ameaças |

## 5. Matriz de Rastreabilidade
![EAPV1.0](imagem/matriz_de_requisitos.png)
